---
title: "Advent of Code 2026 Day 6 解题记录"
date: 2026-12-08T23:05:07+08:00
slug: "advent-of-code-2026-day-6"
draft: false
author: "十布"
summary: "记录 Advent of Code 2026 Day 6 的 C++ 解题过程，涉及多源 BFS、基于公共邻居的网格重建，以及二维仿射变换的参数枚举，作为对近期编程练习的一次记录。"
tags: ["编程", "算法", "记录"]
ShowToc: true
---

**摘要：记录 Advent of Code 2026 Day 6 的 C++ 解题过程，涉及多源 BFS、基于公共邻居的网格重建，以及二维仿射变换的参数枚举，作为对近期编程练习的一次记录。**

最近实在很忙，一边复习一边抽空做今年[Advent of Code](https://adventofcode.com/)的题目，现在做到Day 6了。这半年慢慢养成了常询问gpt修改建议的习惯，代码的风格、思路都有很大进步。这篇就记录一下我现在的c++代码吧哈哈。

## 题目概述

**Day 6：迷雾中的机场（Obscured Airfield）**

原题：[Advent of Code 2026 - Day 6](https://adventofcode.com/2026/day/6)

以下为题意概括，完整题目及示例请参阅原题。

### Part One

给定一个由若干盏灯组成的正方形网格，每盏灯具有唯一的 ID，并通过电线与其上下左右相邻的灯连接。

题目输入仅提供灯之间的连接关系，不提供各盏灯的具体位置。每行输入的格式为 `u-v1,v2,...`，表示节点 `u` 分别与节点 `v1`、`v2` 等相连，所有连接均为无向连接。

要求根据这些连接关系，找出位于正方形网格正中央的灯的 ID。

（我的提交答案为 `1591`。）

### Part Two

在第一问的基础上，进一步确定网格中指定节点的实际坐标。

题目给出了三个节点的真实坐标：

| 节点 ID | 坐标 |
|---|---|
| 1 | (47, 30) |
| 2 | (29, 59) |
| 3 | (56, 35) |

需要根据节点之间的连接关系重建网格，并通过适当的旋转、翻转和平移，使这三个节点与给定坐标对应，最终求出 ID 为 `2026` 的节点的实际坐标。

（我的提交答案为 `43,53`。）

## Part 1 多源 BFS

```cpp
#include <bitset>
#include <cstdio>
#include <iostream>
#include <queue>
#include <string>
#include <vector>

constexpr int kMaxSize = 2100;

std::vector<int> graph[kMaxSize];

void ParseConn(std::string conn) {
  size_t pos = conn.find('-');
  int u = std::stoi(conn.substr(0, pos));
  conn = conn.substr(pos + 1);

  while (conn != "") {
    pos = conn.find(',');
    int v = std::stoi(conn.substr(0, pos));
    graph[u].push_back(v);
    graph[v].push_back(u);

    if (pos == std::string::npos) break;
    conn = conn.substr(pos + 1);
  }
}

int main() {
  freopen("day6.in", "r", stdin);

  std::string conn;
  while (std::cin >> conn) ParseConn(conn);

  std::queue<int> q;
  std::bitset<kMaxSize> visited;
  for (int i = 0; i < kMaxSize; ++i) {
    if (graph[i].size() == 2) {
      q.push(i);
      visited[i] = true;
    }
  }

  while (!q.empty()) {
    int u = q.front();
    q.pop();
    for (int v : graph[u]) {
      if (!visited[v]) {
        q.push(v);
        visited[v] = true;
      }
    }
    if (q.empty()) std::cout << u << '\n';
  }
  return 0;
}
```

## Part 2 公共邻居递推 + 枚举仿射变换

```cpp
#include <bitset>
#include <cmath>
#include <cstdio>
#include <iostream>
#include <string>
#include <vector>

constexpr int kMaxValue = 2100;

std::vector<int> neighbors[kMaxValue];
std::bitset<kMaxValue> visited;

int BoundaryNeighbor(int node) {
  for (int i : neighbors[node]) {
    if (!visited[i] && neighbors[i].size() < 4) {
      visited[i] = true;
      return i;
    }
  }
}

int CommonNeighbor(int left, int top) {
  for (int i : neighbors[left]) {
    for (int j : neighbors[top]) {
      if (i == j && !visited[i]) {
        visited[i] = true;
        return i;
      }
    }
  }
}

void ParseConn(std::string conn) {
  size_t pos = conn.find('-');
  int u = std::stoi(conn.substr(0, pos));
  conn = conn.substr(pos + 1);

  while (conn != "") {
    pos = conn.find(',');
    int v = std::stoi(conn.substr(0, pos));
    neighbors[u].push_back(v);
    neighbors[v].push_back(u);

    if (pos == std::string::npos) break;
    conn = conn.substr(pos + 1);
  }
}

struct Point {
  int x, y;
};

constexpr Point kP1Prime = {47, 30};
constexpr Point kP2Prime = {29, 59};
constexpr Point kP3Prime = {56, 35};

bool Check(Point p1, Point p2, Point p3, int a, int b, int d, int e) {
  if (kP1Prime.x - kP2Prime.x != a * (p1.x - p2.x) + b * (p1.y - p2.y))
    return false;
  if (kP1Prime.x - kP3Prime.x != a * (p1.x - p3.x) + b * (p1.y - p3.y))
    return false;
  if (kP1Prime.y - kP2Prime.y != d * (p1.x - p2.x) + e * (p1.y - p2.y))
    return false;
  if (kP1Prime.y - kP3Prime.y != d * (p1.x - p3.x) + e * (p1.y - p3.y))
    return false;
  return true;
}

Point Transform(Point p, Point p1, Point p2, Point p3) {
  int a, b, c, d, e, f, px, py;
  for (a = -1; a <= 1; ++a) {
    for (b = -1; b <= 1; ++b) {
      for (d = -1; d <= 1; ++d) {
        for (e = -1; e <= 1; ++e) {
          if (Check(p1, p2, p3, a, b, d, e)) {
            c = kP1Prime.x - a * p1.x - b * p1.y;
            f = kP1Prime.y - d * p1.x - e * p1.y;
            px = a * p.x + b * p.y + c;
            py = d * p.x + e * p.y + f;
            return {px, py};
          }
        }
      }
    }
  }
}

int main() {
  freopen("day6.in", "r", stdin);

  std::string conn;
  while (std::cin >> conn) ParseConn(conn);

  // 统计节点数量，初始化坐标系
  int count = 0;
  for (int i = 0; i < kMaxValue; ++i) {
    if (neighbors[i].size() > 0) count++;
  }
  int len = std::sqrt(count);
  std::vector<std::vector<int>> value(len, std::vector<int>(len, 0));

  // 任选一个角作为 (0, 0)
  int corner = -1;
  for (int i = 0; i < kMaxValue; ++i) {
    if (neighbors[i].size() == 2) {
      corner = i;
      break;
    }
  }
  value[0][0] = corner;
  visited[corner] = true;

  // 优先处理第一行、第一列坐标
  for (int y = 1; y < len; ++y) {
    int left = value[0][y - 1];
    value[0][y] = BoundaryNeighbor(left);
  }
  for (int x = 1; x < len; ++x) {
    int top = value[x - 1][0];
    value[x][0] = BoundaryNeighbor(top);
  }

  // 计算剩余节点坐标
  for (int x = 1; x < len; ++x) {
    for (int y = 1; y < len; ++y) {
      int left = value[x][y - 1];
      int top = value[x - 1][y];
      value[x][y] = CommonNeighbor(left, top);
    }
  }

  Point p1, p2, p3, p;
  for (int x = 0; x < len; ++x) {
    for (int y = 0; y < len; ++y) {
      if (value[x][y] == 2026)
        p = {x, y};
      else if (value[x][y] == 1)
        p1 = {x, y};
      else if (value[x][y] == 2)
        p2 = {x, y};
      else if (value[x][y] == 3)
        p3 = {x, y};
    }
  }
  p = Transform(p, p1, p2, p3);
  std::cout << p.x << ',' << p.y << '\n';
  return 0;
}
```

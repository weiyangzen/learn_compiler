# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_bvgraph_test.cpp

## Purpose
`sanitizer_bvgraph_test.cpp` tests bit-vector-backed graph reachability and path operations.

## Important APIs/Data Structures
It defines `SimpleGraph`, typedefs for several bit-vector types, and test helpers `BasicTest()`, `RemoveEdges()`, `Test_isReachable()`, `LongCycle()`, `ShortestPath()`, and `RunAddEdgesTest()`. Gtests cover basic graph operations, edge removal, reachability, cycles, shortest paths, and edge additions.

## Control Flow
The tests instantiate graph variants with different bit-vector backends, add directed edges, remove edges, query reachability, build long and short cycles, compute shortest paths, and compare observed graph structure against expected behavior.

## Dependencies
It depends on `sanitizer_bvgraph.h`, sanitizer test utilities, gtest, and C++ containers and algorithms.

## Integration Points
BVGraph provides compact graph operations for sanitizer analyses that need reachability over small dense node sets.

## Risks
Template coverage spans several bit-vector types but remains synthetic. Shortest-path and reachability behavior can be sensitive to off-by-one errors in node counts or bit-vector growth.

## Test/Build Signals
Runtime signals are all `BVGraph.*` tests passing across backend bit-vector variants, especially after edge removal and cycle construction.

# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_bvgraph.h

## Purpose
Implements a fixed-size directed graph whose adjacency sets are bit vectors. It is a small in-memory graph utility for sanitizer runtime analyses that need reachability and path queries without dynamic graph infrastructure.

## Important APIs/Data Structures
- `template <class BV> class BVGraph`: graph parameterized by a bit-vector type; `kSize` equals `BV::kSize`.
- Adjacency storage `BV v[kSize]`: one bit vector per source node.
- Scratch members `BV t1, t2`: reusable temporaries kept in the object to avoid large stack allocations.
- Graph operations:
  `clear`, `empty`
  `addEdge`, `addEdges`
  `hasEdge`
  `removeEdge`, `removeEdgesTo`, `removeEdgesFrom`
  `isReachable`
  `findPath`
  `findShortestPath`

## Control Flow
Mutation operations map directly to bit updates in adjacency vectors. `addEdges` iterates a source-node set and records which insertions were new. `isReachable` performs a worklist traversal using the scratch bit vectors `t1` and `t2` rather than recursion. `findPath` is recursive DFS bounded by `path_size`, while `findShortestPath` repeatedly asks `findPath` for increasing lengths, effectively brute-forcing the shortest path within the provided bound.

## Dependencies
- Includes `sanitizer_common.h` and `sanitizer_bitvector.h`.
- Requires the `BV` template argument to expose the bit-vector API plus nested `Iterator`.

## Integration Points
This graph is not thread-safe and expects external synchronization, which makes it appropriate for runtime metadata analyses protected by sanitizer-internal locks. The reusable scratch vectors reduce allocation pressure for hot graph traversals.

## Risks
- `findPath` lacks a visited set, so cyclic graphs can recurse repeatedly until the `path_size` limit is exhausted. That is controlled, but potentially expensive and non-obvious.
- `findShortestPath` is simple rather than asymptotically optimal; it can be costly on larger graphs.
- The non-const `hasEdge` comment explicitly acknowledges racy lock-free use as experimental and not proven benign.

## Test/Build Signals
Good coverage would include edge insertion/removal, reachability in cyclic graphs, bounded path discovery, and shortest-path behavior. Thread-safety is intentionally external, so tests should verify correct use under locking rather than internal synchronization.

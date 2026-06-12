# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_bvgraph.h

## Purpose

This header implements a fixed-size directed graph backed by bit vectors. It is intended for sanitizer runtime algorithms that need compact graph reachability and path queries without dynamic allocation.

## Important APIs/Data Structures

`BVGraph<BV>` stores an array `v[kSize]` of outgoing-edge bit vectors, where `kSize` is `BV::kSize`. It exposes `clear`, `empty`, `addEdge`, `addEdges`, `hasEdge`, `removeEdge`, `removeEdgesTo`, `removeEdgesFrom`, `isReachable`, `findPath`, and `findShortestPath`. Temporary bit vectors `t1` and `t2` are members to avoid large stack allocations.

## Control Flow

Edge operations set or clear bits in the outgoing vector for a node. `addEdges` copies a source bit vector into `t1` and adds an edge from each set source node to the target. `isReachable` performs a worklist traversal using `to_visit` and `visited` bit vectors. `findPath` recursively searches depth-first up to a caller-provided path size; `findShortestPath` retries with increasing path limits.

## Dependencies

The file includes `sanitizer_common.h` and `sanitizer_bitvector.h`, relying on sanitizer checks and the bit-vector interface.

## Integration Points

The graph is a reusable utility for sanitizer components that model dependency, suppression, or happens-before-like relationships over a fixed node set. It depends on external locking; the class itself is not thread-safe.

## Risks

The non-const experimental `hasEdge` explicitly allows racy reads and documents that the benignness needs investigation. Recursive `findPath` can revisit nodes through cycles because it does not carry a visited set, so callers must bound `path_size`. Shared temporary vectors make concurrent method calls unsafe without external synchronization.

## Test/Build Signals

Signals include graph unit tests for edge addition/removal, reachability, shortest-path discovery, cycle behavior under bounded paths, and sanitizer builds using both basic and two-level bit-vector backends.

# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stackdepotbase.h

## Purpose
This header implements the generic hash table behind sanitizer stack depots: a mapping from arbitrary values to unique 32-bit ids. It is parameterized by a node type and reused by the concrete stack depot.

## Important APIs/Data Structures
`StackDepotBase<Node, kReservedBits, kTabSizeLog>` exposes `Put`, `Get`, `GetStats`, `LockBeforeFork`, `UnlockAfterFork`, `PrintAll`, and `TestOnlyUnmap`. Internally it uses a fixed bucket table `tab`, a `TwoLevelMap<Node, ...>` for dense node storage, and helper methods `find`, `lock`, and `unlock`.

## Control Flow
`Put` hashes and probes the bucket chain lock-free first, then acquires a bucket-local lock bit embedded in the stored id, retries the search, allocates a new sequential node id if needed, and inserts the new node at the head of the chain. `Get` validates the id and delegates to the stored node, while fork hooks lock the node storage and later scrub stale bucket lock bits in the child.

## Dependencies
It depends on sanitizer atomics, `TwoLevelMap` from `sanitizer_flat_map.h`, mutex/yield helpers, and a `Node` contract supplying `hash`, `eq`, `store`, `load`, `allocated`, and handle/arg types.

## Integration Points
`sanitizer_stackdepot.cpp` instantiates this template as the concrete stack depot. The fork hooks are specifically designed to integrate with runtimes that may call the depot in both parent and child after `fork()`.

## Risks
The child-after-fork recovery explicitly allows hash-table inconsistency and duplicate logical entries as a tradeoff against deadlock. Because `find` trusts `Node::eq`, any weak equality predicate in the node type directly undermines uniqueness guarantees.

## Test/Build Signals
Validation should include insertion races, bucket-lock behavior, and fork-child access after a parent was in the middle of insertion. `GetStats` and `PrintAll` give additional observability during stress tests.

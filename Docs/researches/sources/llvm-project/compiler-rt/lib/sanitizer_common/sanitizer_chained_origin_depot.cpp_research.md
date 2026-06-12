# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_chained_origin_depot.cpp

## Purpose

This file implements storage for chained origins, used by sanitizers that track where uninitialized or tainted data originated across propagation chains. It interns `(here_id, prev_id)` pairs in a stack-depot-style table and returns compact IDs.

## Important APIs/Data Structures

`ChainedOriginDepotDesc` contains `here_id` and `prev_id`. `ChainedOriginDepotNode` stores a hash-table link plus the same two IDs and implements the `StackDepotBase` node contract: `hash`, `eq`, `is_valid`, `store`, `load`, `get_handle`, and nested `Handle`. A static `StackDepotBase<ChainedOriginDepotNode, 4, 20> depot` owns storage.

## Control Flow

`Put` builds a descriptor and calls `depot.Put`, returning whether a new node was inserted and writing the new or existing ID. `Get` retrieves the descriptor, returns `here_id`, and writes `prev_id` to the output pointer. Node hashing uses a Murmur2-style mix over both IDs. Fork handling and test-only unmapping delegate directly to the underlying depot.

## Dependencies

It includes `sanitizer_chained_origin_depot.h` and `sanitizer_stackdepotbase.h`, relying on `StackDepotBase`, `StackDepotStats`, sanitizer integer types, and depot locking/unmapping support.

## Integration Points

MemorySanitizer and related origin-tracking code can use this depot to canonicalize origin chains and avoid storing duplicate `(current stack, previous origin)` pairs. The fork-lock methods integrate with sanitizer pre-fork/post-fork coordination.

## Risks

The hash comments document biased key distributions and historical bucket imbalance risk. The static depot is process-global, so test cleanup uses `TestOnlyUnmap`. `is_valid` accepts all descriptors, so callers are responsible for reserving or interpreting special IDs correctly.

## Test/Build Signals

Useful signals are origin-tracking sanitizer tests, depot interning tests that verify duplicate insertion returns an existing ID, fork tests, and stress tests with many repeated or biased origin chains.

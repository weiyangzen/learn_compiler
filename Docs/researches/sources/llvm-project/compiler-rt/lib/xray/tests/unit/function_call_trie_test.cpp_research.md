# Research: sources/llvm-project/compiler-rt/lib/xray/tests/unit/function_call_trie_test.cpp

## Purpose

`function_call_trie_test.cpp` validates XRay profiling's function-call trie construction, timing aggregation, missing-entry handling, copying, merging, and aligned placement.

## Important APIs and Data Structures

It exercises `FunctionCallTrie`, allocator-backed nodes, enter/exit event handling, deep-copy support, `mergeInto()`, and trie iterators/roots.

## Control Flow

Tests feed synthetic call sequences with timestamps, including normal nesting, missing entries/exits, TSC overflow, multiple roots, deep stacks, copy/merge operations, and placement-new construction over aligned storage.

## Dependencies

It depends on `xray_function_call_trie.h`, `xray_allocator.h`, GoogleTest, and sanitizer/XRay utility types.

## Integration Points

The profiling collector uses function-call tries to aggregate per-thread traces before serialization and merging.

## Risks

Stack imbalance and TSC wraparound can corrupt aggregated durations. Deep copy/merge must preserve tree shape and cumulative time without aliasing allocator-owned nodes.

## Test and Build Signals

Runtime signals are all `FunctionCallTrieTest.*` cases passing, particularly missing-event tolerance, deep stack handling, copy/merge correctness, and alignment checks.

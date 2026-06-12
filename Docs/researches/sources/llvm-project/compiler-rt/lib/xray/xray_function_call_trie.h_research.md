# Research: sources/llvm-project/compiler-rt/lib/xray/xray_function_call_trie.h

## Purpose

`xray_function_call_trie.h` defines the per-thread profiling data structure that records observed call stacks and accumulates local timing data for XRay-instrumented functions.

## Important APIs and Data Structures

`FunctionCallTrie::Node` stores parent, callee array, call count, cumulative local time, and function id. `NodeIdPair` maps callee function ids to nodes. `Allocators` hosts placement storage for segmented-array allocators and can be initialized from raw buffers or size limits. The trie owns node, root, and shadow-stack arrays plus `OverflowedFunctions`.

## Control Flow

`enterFunction()` creates or finds a root/callee node and pushes it onto the shadow stack. If allocator capacity is exceeded, it tracks overflowed entries. `exitFunction()` pops shadow-stack entries until the matching function id is found, computes elapsed cycles with wraparound handling, increments call counts, and attributes local time after subtracting child time. `deepCopyInto()` and `mergeInto()` traverse roots depth-first to copy or merge profiling data.

## Dependencies

It depends on `BufferQueue` for allocator backing buffers, `xray_segmented_array.h` for storage, profiling flags for allocator sizes, sanitizer memory helpers, and `xray_defs.h`.

## Integration Points

`xray_profiling.cpp` creates one trie per thread and records handler events. `xray_profile_collector.cpp` receives moved tries, serializes roots and paths, and resets allocator-owned buffers.

## Risks

Timing assumes synchronized TSCs across CPUs and only TODO-tracks CPU migration. Allocator exhaustion changes behavior through `OverflowedFunctions`. Merge/copy operations are explicitly not thread-safe and rely on destination allocator capacity.

## Test and Build Signals

Signals include function call trie unit tests, profiling tests with nested calls, recursive call stacks, allocator exhaustion, TSC wraparound, and merge/copy behavior under constrained arenas.

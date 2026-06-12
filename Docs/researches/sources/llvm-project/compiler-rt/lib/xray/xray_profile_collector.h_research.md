# Research: sources/llvm-project/compiler-rt/lib/xray/xray_profile_collector.h

## Purpose

`xray_profile_collector.h` declares the in-process profiling collector service used to consolidate per-thread function-call tries.

## Important APIs and Data Structures

Within `profileCollectorService`, it declares `post()`, `serialize()`, `reset()`, and `nextBuffer()`. `post()` takes ownership of a `FunctionCallTrie`, its allocators, backing buffers, associated `BufferQueue`, and `ThreadID`.

## Control Flow

Profiling threads hand off completed tries through `post()`. The profiler finalization path calls `serialize()` to produce compact blocks. Initialization and flushing call `reset()` to clear service state. Buffer consumers call `nextBuffer()` to iterate serialized profile data.

## Dependencies

It depends on `xray_function_call_trie.h` and the XRay log interface for `XRayBuffer` and `ThreadID`.

## Integration Points

`xray_profiling.cpp` is the primary producer and lifecycle driver. `xray_profile_collector.cpp` implements the service, and the log interface invokes `nextBuffer()` through the selected profiling mode's buffer iterator.

## Risks

The ownership contract is move-based and non-obvious: once posted, the collector owns trie memory and queue buffers. Misusing the API can double-release buffers or leak per-thread arenas. Serialization format comments are part of the reader contract.

## Test and Build Signals

Signals include compile checks for move-only trie ownership, collector tests for posting and serialization, profiling mode tests for buffer iteration, and reset tests proving resources are released between runs.

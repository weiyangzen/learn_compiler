# Research: sources/llvm-project/compiler-rt/lib/xray/xray_profile_collector.cpp

## Purpose

`xray_profile_collector.cpp` implements the global collector service that receives per-thread `FunctionCallTrie` data, serializes it into profiling buffers, and exposes those buffers through the XRay log iterator protocol.

## Important APIs and Data Structures

The file defines collector globals, `ThreadData`, `ProfileBuffer`, profiling file and block headers, arrays for thread data and serialized buffers, and the `CollectorInitialized` latch. Public namespace functions are `post()`, `serialize()`, `reset()`, and `nextBuffer()`. Internal helpers populate leaf-to-root profile records and serialize them into binary blocks.

## Control Flow

Threads call `post()` with moved trie, allocator, buffer, and thread id ownership. If the collector is inactive, resources are destroyed/released immediately. `serialize()` clears old profile buffers, walks each trie, builds path records, computes block sizes, allocates output buffers, and writes block payloads. `reset()` tears down serialized buffers, releases thread-owned queue buffers, reinitializes global collector storage, and marks the collector active. `nextBuffer()` yields a file header followed by serialized blocks.

## Dependencies

It depends on `FunctionCallTrie`, XRay log buffer types, sanitizer common helpers, `xray_allocator.h`, profiling flags, segmented arrays, pthread once, and process/time helpers.

## Integration Points

`xray_profiling.cpp` posts thread-local tries and installs `nextBuffer()` as the profiling mode iterator. `profilingFlush()` writes buffers returned by this service.

## Risks

Ownership transfer is delicate: buffers must be released exactly once whether append succeeds or fails. Serialization uses fixed arena sizes, so large profiles can be truncated by allocator failure. `nextBuffer()` uses static header storage and block numbers to advance.

## Test and Build Signals

Signals include profile collector unit tests, profiling flush tests, reset/reinitialize cycles, thread-exit posting tests, empty-profile behavior, and binary profile decoder checks for headers, block sizes, paths, counts, and local times.

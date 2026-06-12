# Research: sources/gcc/libsanitizer/asan/asan_allocator.h

## Purpose
This header defines the ASan allocator interface and the heap metadata/view types consumed across the runtime. It is the primary contract between allocation internals and reporting, debugging, activation, interception, and leak-sanitizer code.

## Important APIs/Data Structures
Key declarations are `AllocType`, `AllocatorOptions`, `AsanChunkView`, `AsanChunkFifoList`, `AsanMapUnmapCallback`, allocator parameter templates `AP64` and `AP32`, `AsanThreadLocalMallocStorage`, and the exported allocation APIs such as `asan_malloc`, `asan_memalign`, `asan_new`, and `asan_delete`. `AsanChunkView` exposes stable inspection methods like `IsAllocated`, `Beg`, `UsedSize`, `AllocTid`, and stack-id retrieval without exposing raw chunk layout.

## Control Flow
The header itself has no runtime flow, but it structures how callers use the allocator. Callers initialize or reconfigure through `InitializeAllocator`, `ReInitializeAllocator`, `ApplyAllocatorOptions`, and `GetAllocatorOptions`; allocate/free through the `asan_*` entry points; and inspect heap ownership with `FindHeapChunkByAddress` and `FindHeapChunkByAllocBeg`.

## Dependencies
It depends on runtime flags, interceptors, internal ASan types, sanitizer allocator templates, intrusive lists, and platform feature macros. The allocator-space and size-class configuration branches make the interface platform-aware, especially for Fuchsia, Android, Apple, Windows, and 32-bit fallbacks.

## Integration Points
`asan_activation.cpp` uses `AllocatorOptions` and reinitialization hooks, `asan_descriptions.*` uses `AsanChunkView`, `asan_debugging.cpp` uses heap lookup and stack-id accessors, and `asan_errors.h` refers to `AllocType`. LSan-specific metadata and iteration in `asan_allocator.cpp` are enabled by the layout and enum definitions declared here.

## Risks
This header encodes layout assumptions and platform allocator tunings that must match the implementation exactly. Any drift in `AllocatorOptions`, chunk-view semantics, or size-class parameters can produce silent ABI or behavioral mismatches across multiple runtime units.

## Test/Build Signals
The file is a high-fanout internal header included by many ASan sources, so compile success is a strong signal that allocator contracts still line up. Its platform-conditional allocator parameter blocks also act as build-time guards for target-specific configurations.

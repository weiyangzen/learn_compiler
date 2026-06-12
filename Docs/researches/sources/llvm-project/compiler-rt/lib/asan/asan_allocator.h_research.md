# Research: sources/llvm-project/compiler-rt/lib/asan/asan_allocator.h

## Purpose

`asan_allocator.h` declares ASan's private allocator interface, allocator configuration, chunk views, platform allocator parameters, thread-local allocator storage, malloc/new wrappers, and LSan bridge hooks.

## Important APIs/Data Structures

Important types include `AllocType`, `AllocatorOptions`, `AsanChunkView`, `AsanChunkFifoList`, `AsanMapUnmapCallback`, platform-specific `SizeClassMap`/`PrimaryAllocator` aliases, `AsanAllocator`, `AllocatorCache`, and `AsanThreadLocalMallocStorage`. Important functions include `InitializeAllocator()`, `ReInitializeAllocator()`, `ApplyAllocatorOptions()`, `GetAllocatorOptions()`, heap-chunk lookup helpers, `asan_malloc()`/`asan_free()` families, C++ `asan_new()`/`asan_delete()` families, `asan_mz_*()` helpers, `PrintInternalAllocatorStats()`, and `AsanSoftRssLimitExceededCallback()`.

## Control Flow

Runtime setup initializes allocator options, then malloc/new interceptors call the declared wrappers with captured stack traces. Thread-local storage provides allocator and quarantine caches; commit-back drains those caches. Diagnostic code queries `AsanChunkView` to classify addresses and retrieve allocation/free stack IDs.

## Dependencies

The header depends on ASan flags, interceptors, internal definitions, sanitizer allocator/list/platform support, and platform macros that choose 64-bit or 32-bit allocator configurations.

## Integration Points

`asan_allocator.cpp`, malloc interceptors, C++ new/delete interceptors, ASan reports, LSan integration, and activation/reconfiguration code use this header as the allocator contract.

## Risks

Allocator constants and size-class maps are platform-sensitive, especially Fuchsia/RISC-V, AIX, Android AArch64, and Windows. `AsanChunkView` assumes valid underlying metadata. Reinitialization and LSan integration depend on stable chunk layout and state transitions.

## Test/Build Signals

Build signals include compiling on allocator64 and allocator32 targets. Runtime signals include successful malloc/free/new/delete interception, quarantine behavior, redzone poisoning, LSan seeing ASan chunks, correct chunk lookup near redzones, and allocator stats/option changes taking effect.

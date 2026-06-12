# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/wrappers_c.cpp

## Purpose
Exports Scudo C allocation wrappers and mallinfo-style stats around the global Scudo allocator instance.

## Important APIs/Data Structures
Defines the global `Allocator`, hook reporting helpers, and C interfaces including `malloc`, `calloc`, `free`, sized free variants, `memalign`, `posix_memalign`, `pvalloc`, `valloc`, `realloc`, `reallocarray`, `malloc_usable_size`, `malloc_iterate`, and stats-related functions.

## Control Flow
Each wrapper validates ABI-specific arguments, calls the allocator with the correct `Chunk::Origin` and alignment, reports hooks, and maps null returns to errno where required. `realloc` reports a deallocation before attempting resize and restores an allocation report on failure.

## Dependencies
Depends on Scudo allocator config/interface headers, wrapper checks, mallinfo structures, errno, platform macros, and optional hook symbols.

## Integration Points
This is the C ABI boundary used by libc allocation replacement and by C++ wrappers sharing the same allocator object.

## Risks
ABI differences matter: Android alignment behavior and mallinfo aliases differ from other platforms. Hook reporting is not atomic around realloc. Invalid alignment/overflow behavior depends on `canReturnNull` versus fatal reporting.

## Test/Build Signals
Build signals are exported weak symbols with optional prefixing. Runtime signals include allocator tests for overflow, alignment, errno, hooks, mallinfo fields, and realloc failure semantics.

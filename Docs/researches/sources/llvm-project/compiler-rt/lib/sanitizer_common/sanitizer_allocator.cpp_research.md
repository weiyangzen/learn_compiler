# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator.cpp

## Purpose
Implements sanitizer_common internal allocation helpers, low-level bump allocation, and process-wide allocator status flags.

## Important APIs/Data Structures
Defines allocator names, `internal_allocator()`, `InternalAlloc`, `InternalRealloc`, `InternalReallocArray`, `InternalCalloc`, `InternalFree`, allocator force lock/unlock, `LowLevelAllocator::Allocate`, `GetGlobalLowLevelAllocator`, low-level alignment/callback setters, OOM flags, allocator-may-return-null flag, and RSS-limit flag.

## Control Flow
`internal_allocator()` lazily initializes a placement-constructed `InternalAllocator` under a spin mutex. Raw allocation helpers use a shared locked cache when no caller cache is supplied. Public internal allocation APIs report fatal OOM instead of returning null. Array/calloc paths check multiplication overflow. `LowLevelAllocator` rounds requests, mmaps a new slab when exhausted, optionally invokes a callback, and bumps the current pointer. Status setters/readers use atomics.

## Dependencies
Depends on sanitizer allocator headers, checks, internal allocator type, atomics, common reporting/mmap utilities, and platform definitions.

## Integration Points
Many sanitizer runtimes use these internal allocation APIs before or instead of intercepted malloc. RTSan context allocation and suppression infrastructure indirectly rely on this allocator. `sanitizer_allocator.h` exposes the declarations and includes allocator building blocks.

## Risks
Internal allocator initialization must be recursion-safe enough for sanitizer startup. Public helpers die on OOM, so callers expecting nullable allocation must use lower-level policies elsewhere. The shared cache path serializes on a mutex. Low-level allocator memory is not individually freed.

## Test/Build Signals
Sanitizer_common allocator tests and sanitizer runtime startup tests are key signals. Overflow checks can be validated through calloc/reallocarray failure tests.


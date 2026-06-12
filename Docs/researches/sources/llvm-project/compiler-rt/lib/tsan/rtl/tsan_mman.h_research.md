# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_mman.h

## Purpose
This header declares TSan memory-management entry points used by interceptors, runtime internals, and helper code. It is the local contract for user allocation wrappers, internal allocation, allocator lifecycle, fork locking, and processor cache management.

## Important APIs/Data Structures
The header defines `kDefaultAlignment = 16`. It declares allocator lifecycle functions, global processor locks, `user_alloc_internal`, `user_free`, malloc-family wrappers, `user_alloc_usable_size`, hook invocation helpers, and internal allocation functions `Alloc` and `FreeImpl`. It also defines templates `New`, `Free`, and `DestroyAndFree`.

## Control Flow
The header has only template control flow. `New` allocates internal memory and placement-news an object. `Free` checks null, calls `FreeImpl`, and clears the pointer. `DestroyAndFree` calls the destructor before `Free`.

## Dependencies
It includes `tsan_defs.h` for TSan core types such as `uptr`, `ThreadState`, and `Processor`. Implementations live in `tsan_mman.cpp`.

## Integration Points
POSIX and macOS malloc interceptors include this header to route user allocation APIs into TSan. Annotation code uses `Alloc` and `New` for internal metadata. Java interface code uses allocation lifecycle callbacks declared here indirectly through RTL declarations.

## Risks
The header exposes low-level allocator functions that assume a valid `ThreadState` and often a wired processor. Misuse during no-malloc regions or without processor state can trigger internal checks. Template `Free` does not call destructors, so callers must choose `DestroyAndFree` for owned objects.

## Test/Build Signals
Build signals include consumers compiling with forward-declared TSan types from `tsan_defs.h`. Runtime tests should indirectly cover this header through allocator initialization, interceptor allocation paths, internal `New/DestroyAndFree` users, and fork-locking paths.

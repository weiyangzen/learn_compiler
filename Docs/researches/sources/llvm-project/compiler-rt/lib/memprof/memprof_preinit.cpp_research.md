# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_preinit.cpp

## Purpose
Provides MemProf's preinit-array entry for static runtime initialization before user constructors execute.

## Important APIs/Data Structures
The important artifact is the `.preinit_array` entry named `preinit`, initialized to `__memprof_preinit` when `SANITIZER_CAN_USE_PREINIT_ARRAY` is true. The actual initialization function is declared in `memprof_interface_internal.h` and defined elsewhere in the runtime.

## Control Flow
The flow is minimal: the loader walks `.preinit_array`, calls `__memprof_preinit`, and regular constructors subsequently allocate through an initialized runtime.

## Dependencies
Depends on `memprof_internal.h` and toolchain support for preinit arrays. It is listed separately as `MEMPROF_PREINIT_SOURCES` in CMake.

## Integration Points
Integrates with static `clang_rt.memprof` and `clang_rt.memprof-preinit` runtimes, allocator initialization, and profile timestamp setup.

## Risks
Risks include initialization recursion if preinit itself triggers intercepted allocation and unsupported behavior in dynamic preload configurations where constructor-based initialization is used instead.

## Test/Build Signals
Build signals are inclusion in `RTMemprof_preinit` and static runtime targets. Tests should verify global-constructor allocations and timestamps are captured.

## Additional Notes
Additional notes: The preinit pointer is marked `used` so the compiler and linker do not discard it as an unreferenced static. It is also isolated in `MEMPROF_PREINIT_SOURCES`, allowing the build to package preinit behavior separately from the core runtime objects.

# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_preinit.cpp

## Purpose
Provides the preinit hook for standalone LSan where supported. It arranges for early runtime initialization before regular constructors can allocate memory.

## Important APIs/Data Structures
The important artifact is the `.preinit_array` entry named `preinit`, initialized directly to `__lsan_init` when `SANITIZER_CAN_USE_PREINIT_ARRAY` is true.

## Control Flow
Control flow is intentionally early and minimal: when the loader processes `.preinit_array`, this file's function pointer invokes `__lsan_init` so interceptors, allocator state, thread state, and flags are ready before user global constructors run.

## Dependencies
Depends on `lsan.h` or the standalone runtime initialization declaration and sanitizer platform guards. It is tied to toolchain support for preinit arrays.

## Integration Points
Integrates with the runtime startup sequence, allocator interceptors, and leak-at-exit installation. Early initialization reduces missed allocations from constructors.

## Risks
Risks include platforms without preinit-array support, initialization recursion through intercepted allocation, and ordering conflicts with dynamic runtime loading. The hook must remain tiny to avoid using uninitialized runtime state.

## Test/Build Signals
Build signals are inclusion in standalone static runtime preinit object lists. Tests should verify global-constructor allocations are tracked and dynamic builds that do not use this path still initialize via interceptors.


# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_platform_windows.cpp

## Purpose
This file is the Windows-specific platform stub for the TSan runtime subset. It provides empty definitions for platform hooks that are required by shared runtime code.

## Important APIs/Data Structures
The file defines `WriteMemoryProfile`, `InitializePlatformEarly`, and `InitializePlatform` inside `__tsan` when `SANITIZER_WINDOWS` is true. No local data structures are introduced.

## Control Flow
All functions are no-ops. Startup can call early and normal platform initialization without performing Windows-specific address-space setup here. Memory profiling requests return an unchanged buffer because the function body is empty.

## Dependencies
It includes `sanitizer_common/sanitizer_platform.h` for the platform guard and `tsan_platform.h` for declarations and types such as `uptr` and `u64`.

## Integration Points
This file satisfies symbols referenced by `tsan_rtl.cpp` and other runtime code on Windows builds. Other Windows-specific behavior, if present, must live outside this file.

## Risks
Because the hooks are empty, any runtime path that assumes POSIX-like memory protection, profiling, or early validation must be implemented elsewhere for Windows. Memory profile output cannot be trusted to include Windows data from this file alone.

## Test/Build Signals
The main signal is successful Windows compilation and linking. Runtime tests should verify that Windows shadow mapping and initialization are supplied by other files or layers, since this file itself does not validate them.

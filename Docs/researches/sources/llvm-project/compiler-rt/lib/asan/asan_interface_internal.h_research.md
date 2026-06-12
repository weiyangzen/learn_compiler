# Research: sources/llvm-project/compiler-rt/lib/asan/asan_interface_internal.h

## Purpose
This header declares the internal ASan runtime ABI called by compiler instrumentation and runtime clients.

## Important APIs/Data Structures
It declares `__asan_init`, version mismatch checking, `__asan_global_source_location`, `__asan_global`, global registration hooks, shadow setters, stack poison/unpoison APIs, no-return cleanup, user poisoning APIs, report query APIs, load/store checking functions, memory intrinsic wrappers, C++ array cookie hooks, alloca hooks, default suppressions, vfork handling, and allocation context update.

## Control Flow
The header has declaration-only flow. Instrumented code calls these functions at startup, around memory accesses, around global initialization, and for generated stack/alloca instrumentation.

## Dependencies
It includes sanitizer internal definitions and `asan_init_version.h`. It aliases `uptr`, `u64`, and `u32` from `__sanitizer`.

## Integration Points
Compiler-generated code, runtime implementation files, export lists, platform global registration, and allocator/reporting subsystems use these declarations as the ABI contract.

## Risks
Changing `__asan_global` or function signatures is ABI-breaking and may require a version mismatch symbol bump. The header exposes weak hooks that platforms handle differently.

## Test/Build Signals
Instrumented code link tests, ABI version tests, and global metadata tests validate this interface. Mismatches appear as unresolved symbols or runtime registration failures.

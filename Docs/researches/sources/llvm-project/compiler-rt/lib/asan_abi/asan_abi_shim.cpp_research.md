# Research: sources/llvm-project/compiler-rt/lib/asan_abi/asan_abi_shim.cpp

## Purpose
This file exposes traditional ASan runtime symbols and forwards them to the stable ABI functions declared in `asan_abi.h`. It is the adapter between compiler-emitted ASan calls and a stable ABI implementation.

## Important APIs/Data Structures
It includes `asan_interface_internal.h` for ASan internal types such as `uptr`, `u32`, `u64`, and `__asan_global`. It defines wrappers for global registration, dynamic initialization, memory intrinsics, initialization, report load/store variants, checked load/store variants, poison APIs, shadow setters, fake-stack APIs, and stack malloc/free scale variants.

## Control Flow
Most functions cast legacy integer address arguments to pointers, normalize fixed-size variants into size-parameterized ABI calls, and pass an `abort` boolean for fatal versus noabort variants. `__asan_register_elf_globals` and unregister convert `uptr` flags to `bool`, call the ABI function, then write the flag back. `__asan_init` performs static size assertions before forwarding.

## Dependencies
It depends on the ASan internal interface header, the stable ABI header, C linkage, and static type-size assumptions for `uptr`, `u64`, and `u32`.

## Integration Points
Compiler instrumentation typically calls symbols like `__asan_load4`, `__asan_report_store8`, and `__asan_stack_malloc_3`; this shim maps those calls onto stable `__asan_abi_*` functions. The CMake file builds it into `clang_rt.asan_abi` on Apple.

## Risks
Parameter ordering must be exact. The experimental report wrappers for fixed-size load/store variants are a sensitive area because they combine address, size, and experiment-id arguments. Stub ABI implementations underneath would make the shim non-protective.

## Test/Build Signals
Build success proves symbol definitions compile. Runtime ABI conformance tests should check every fixed-size and `N` variant forwards the correct address, size, experiment id, and abort flag.

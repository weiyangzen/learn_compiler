# Research: sources/gcc/libsanitizer/hwasan/hwasan_interceptors_vfork.S

## Purpose
This assembly file wires HWASan into sanitizer_common’s architecture-specific `vfork` interception stubs by defining the spill area symbol and the handler callback used after `vfork`.

## Important APIs/Data Structures
Its effective API is macro-based: `COMMON_INTERCEPTOR_SPILL_AREA` is set to `__hwasan_extra_spill_area`, and `COMMON_INTERCEPTOR_HANDLE_VFORK` is set to `__hwasan_handle_vfork`. It then includes the AArch64, RISC-V, and x86_64 sanitizer_common `vfork` interceptor bodies.

## Control Flow
When building on Linux with interceptors enabled, the included architecture-specific assembly emits the real wrapper logic. This file only parameterizes that logic and appends `NO_EXEC_STACK_DIRECTIVE` plus `GNU_PROPERTY_BTI_PAC_GCS`.

## Dependencies
It depends on `sanitizer_asm.h`, `builtins/assembly.h`, and the sanitizer_common architecture-specific include fragments.

## Integration Points
The generated wrapper collaborates with `__hwasan_handle_vfork` implemented in the core runtime and is installed through the interceptor initialization path in `hwasan_interceptors.cpp`.

## Risks
Because the real logic is imported from included assembly fragments, correctness depends on macro names staying aligned with sanitizer_common expectations. Architecture support also has to stay synchronized across this file and the C++ runtime.

## Test/Build Signals
The Linux/interceptor preprocessor guard is the primary build signal. Successful assembly and correct `vfork` handling under sanitizer tests validate the integration.

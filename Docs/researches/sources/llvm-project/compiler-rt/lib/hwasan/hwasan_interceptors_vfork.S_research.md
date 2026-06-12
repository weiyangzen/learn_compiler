# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_interceptors_vfork.S

## Purpose
This assembly file wires HWASan into sanitizer common `vfork` interception. It supplies HWASan-specific spill-area and stack-cleanup hooks to the architecture-specific common vfork assembly implementations.

## Important APIs/Data Structures
The key macros are `COMMON_INTERCEPTOR_SPILL_AREA`, mapped to `__hwasan_extra_spill_area`, and `COMMON_INTERCEPTOR_HANDLE_VFORK`, mapped to `__hwasan_handle_vfork`. It includes common vfork assembly snippets for AArch64, RISC-V64, and x86_64.

## Control Flow
When building on Linux with interceptors enabled, the included common assembly emits vfork wrappers that use the spill area and call the HWASan vfork handler. Outside that configuration, the file only emits non-executable-stack and GNU property directives.

## Dependencies
It depends on sanitizer assembly macros, builtins assembly helpers, and sanitizer common architecture-specific vfork include files. It also depends on `hwasan.cpp` providing `__hwasan_extra_spill_area` and `__hwasan_handle_vfork`.

## Integration Points
The file is listed in `HWASAN_RTL_SOURCES` by CMake and complements `hwasan_interceptors.cpp`, which declares/intercepts `vfork`.

## Risks
Assembly inclusion is gated by `defined(__linux__) && HWASAN_WITH_INTERCEPTORS`; other platforms get no wrapper. Hook signatures must remain compatible with sanitizer common vfork assembly expectations.

## Test/Build Signals
Linux interceptor builds validate assembly inclusion. Runtime vfork tests should show stack tags are cleared in the child-sensitive stack region and that no executable stack is requested.

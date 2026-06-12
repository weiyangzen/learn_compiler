# Research: sources/llvm-project/compiler-rt/lib/asan/asan_interceptors_vfork.S

## Purpose
This assembly wrapper includes architecture-specific vfork interceptors that preserve ASan state around `vfork` on Linux.

## Important APIs/Data Structures
It defines `COMMON_INTERCEPTOR_SPILL_AREA` as `__asan_extra_spill_area` and `COMMON_INTERCEPTOR_HANDLE_VFORK` as `__asan_handle_vfork`, then includes sanitizer common vfork assembly snippets for AArch64, ARM, i386, LoongArch64, RISC-V64, and x86_64.

## Control Flow
The included assembly provides the actual wrapper flow. This file selects it only under `__linux__` and emits `NO_EXEC_STACK_DIRECTIVE` to mark the stack non-executable.

## Dependencies
It depends on `sanitizer_common/sanitizer_asm.h` and the sanitizer common architecture-specific `.inc.S` files.

## Integration Points
`asan_interceptors.cpp` declares and initializes the `vfork` interceptor when `ASAN_INTERCEPT_VFORK` is enabled. The handler connects the assembly wrapper to ASan no-return/fork handling.

## Risks
Assembly inclusion must match supported Linux architectures and calling conventions. Incorrect spill-area handling can corrupt parent/child state around `vfork`.

## Test/Build Signals
Architecture-specific Linux builds validate assembly syntax. Runtime tests should cover `vfork` with ASan stack handling and non-executable stack metadata.

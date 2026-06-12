# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors_vfork_riscv64.inc.S

## Purpose
This RISC-V 64 Linux assembly wrapper intercepts `vfork`, preserving the return address outside the stack so sanitizer cleanup can run safely after the parent resumes.

## Important APIs/data structures
The wrapper defines `ASM_WRAPPER_NAME(vfork)`, references `_ZN14__interception10real_vforkE`, and calls `COMMON_INTERCEPTOR_SPILL_AREA` and `COMMON_INTERCEPTOR_HANDLE_VFORK`.

## Control flow
The wrapper saves `ra` in a temporary stack slot, calls the spill-area helper, restores `ra`, and stores it in the off-stack spill area. It loads the real `vfork` pointer into `x10`, calls it with `jalr`, and saves the return value. A zero return skips cleanup for the child. A nonzero parent return calls `COMMON_INTERCEPTOR_HANDLE_VFORK` with the old stack pointer, then restores `ra` and `x10` and returns.

## Dependencies
It is compiled for `defined(__riscv) && __riscv_xlen == 64` on Linux. It depends on `sanitizer_asm.h`, RISC-V calling conventions, and common sanitizer trampoline macros.

## Integration points
The file is one of the architecture-specific assembly bodies used by the shared common interceptor runtime for `vfork` interception.

## Risks
The file must not leave state on a stack frame that child execution can clobber. Return-value handling uses `x10`/`a0`; any mismatch with ABI expectations would misclassify parent/child execution or corrupt the returned pid.

## Test/build signals
Signals include RISC-V 64 Linux compiler-rt builds and sanitizer runtime tests around `vfork`, especially stack-shadow cleanup and return address preservation under position-independent linking.

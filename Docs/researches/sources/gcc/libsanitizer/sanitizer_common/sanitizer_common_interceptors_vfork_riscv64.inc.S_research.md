# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors_vfork_riscv64.inc.S

## Purpose
This assembly file supplies the Linux RV64 `vfork` interceptor. It adapts the common sanitizer `vfork` strategy to RISC-V register and call conventions.

## Important APIs/Data Structures
It uses `COMMON_INTERCEPTOR_SPILL_AREA`, `COMMON_INTERCEPTOR_HANDLE_VFORK`, and the shared `real_vfork` pointer symbol. The active registers are `ra`, `sp`, and `x10`/`a0`.

## Control Flow
The stub saves `ra` to a temporary stack slot, writes it into the spill area, and calls the real `vfork` through `la` plus `jalr`. It then preserves the return value, skips the callback in the child path, and in the parent passes the original stack pointer to `COMMON_INTERCEPTOR_HANDLE_VFORK`. Finally it reloads `ra`, restores `x10`, and returns.

## Dependencies
It depends on Linux RV64 and `sanitizer_asm.h`, along with the common interception naming and trampoline macros.

## Integration Points
The object slots into the same sanitizer `vfork` interception layer as the x86 and ARM variants, with a shared C/C++ handler clearing stack shadowing after the parent resumes.

## Risks
The stub relies on exact RISC-V calling conventions and on the assumption that the child sees a clean path with no extra handler call. Any mismatch in saved `ra`, argument register use, or return value preservation would lead to post-`vfork` corruption.

## Test/Build Signals
The guard is `(defined(__riscv) && (__riscv_xlen == 64)) && defined(__linux__)`, so architecture selection is explicit. Successful assembly of the wrapper, trampoline, and alias symbols is the primary build signal.

# Research: sources/linux/tools/testing/selftests/arm64/abi/syscall-abi-asm.S

## Purpose
This assembly file performs the low-level register setup, syscall invocation, and register capture for the arm64 syscall ABI preservation test.

## Important APIs/Data Structures
It exports `do_syscall(int sve_vl, int sme_vl)` and accesses global buffers from `syscall-abi.c` such as `gpr_in/out`, `fpr_in/out`, `z_in/out`, `p_in/out`, `ffr_in/out`, `za_in/out`, `zt_in/out`, and `svcr_in/out`. It defines raw instruction macros for ZA and ZT load/store and uses `svc #0`.

## Control Flow
`do_syscall()` saves callee-saved state, optionally enables SME state, loads input GPR/FPSIMD/SVE/SME register values, executes the syscall number stored in x8, saves post-syscall register state back to global buffers, clears SVCR when needed, restores callee-saved registers, and returns to C checks.

## Dependencies
The file depends on arm64 SVE/SME assembler support, system-register encodings, `syscall-abi.h` SVCR bit definitions, and globals defined by `syscall-abi.c`.

## Integration Points
Linked into the `syscall-abi` test by the ABI Makefile. It is the execution engine for the C-side register validation matrix.

## Risks
Raw `.inst` encodings for SME operations are architecture-specific and can be hard to audit. Any mismatch between global buffer size/layout in C and assembly access patterns can corrupt checks or crash.

## Test/Build Signals
Assembler failures indicate missing toolchain support for SVE/SME syntax. Runtime failures appear as C-side mismatch messages for specific register classes.

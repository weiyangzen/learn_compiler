# Research: sources/linux/tools/testing/selftests/arm64/abi/syscall-abi.c

## Purpose
This kselftest validates arm64 syscall ABI preservation and clearing rules across GPR, FPSIMD, SVE, SME, ZA, ZT, FFR, predicate registers, and SVCR state.

## Important APIs/Data Structures
It defines global input/output buffers for each register class, `struct syscall_cfg` for syscalls under test, setup/check function pairs in `regset[]`, and vector-length arrays for SVE/SME. It uses `getauxval()`, `prctl(PR_SVE_SET_VL)`, `prctl(PR_SME_SET_VL)`, and assembly function `do_syscall()`.

## Control Flow
`main()` enumerates supported SVE and SME vector lengths, computes the kselftest plan, reports SME/FA64 support, and tests `getpid()` and `sched_yield()`. For each syscall, `test_one_syscall()` runs FPSIMD-only, every SVE VL, every SME VL, and combined SVE/SME states with SM and/or ZA bits set. Each test fills input buffers, calls `do_syscall()`, then checks expected preservation/zeroing.

## Dependencies
It depends on arm64 HWCAP definitions, SVE/SME signal-context size macros, `syscall-abi.h`, and the assembly companion source.

## Integration Points
Built as `syscall-abi` by the ABI Makefile. It exercises kernel syscall entry/exit behavior for user-visible architectural state.

## Risks
Runtime cost scales with supported vector lengths. The test encodes detailed ABI expectations, so architectural ABI changes or new SME variants may require updates. It assumes the assembly captures state exactly as the C checks expect.

## Test/Build Signals
Failures print register-class mismatch messages with syscall name and vector length. The plan size is dynamic based on detected vector lengths and the number of syscalls.

# Research: sources/linux/tools/testing/selftests/arm64/fp/fp-ptrace.c

## Purpose
Comprehensive ptrace regression test for arm64 floating-point register state. It verifies that FPSIMD, SVE, streaming SVE, SME ZA, SME2 ZT, SVCR, vector length changes, and FPMR survive ptrace reads/writes and match the actual architectural state saved by `fp-ptrace-asm.S`.

## Important APIs/Data Structures
Global input/expected/output buffers model each register class: `v_*`, `z_*`, `p_*`, `ffr_*`, `za_*`, `zt_*`, and scalar `fpmr_*`, `sve_vl_out`, `sme_vl_out`, `svcr_*`. `struct test_config` carries SVE/SME input and expected VL/SVCR values. `struct test_definition` defines a named case with support predicate, expected-state mutator, and ptrace write callback. It uses `PTRACE_GETREGSET`/`PTRACE_SETREGSET` for `NT_PRFPREG`, `NT_ARM_SVE`, `NT_ARM_SSVE`, `NT_ARM_ZA`, `NT_ARM_ZT`, and `NT_ARM_FPMR`, plus `prctl(PR_SVE_SET_VL)` and `prctl(PR_SME_SET_VL)`.

## Control Flow
`main()` probes supported SVE and SME vector lengths, computes a kselftest plan, installs a timeout handler, then runs SVE-only and SME matrix tests. Each test initializes random register buffers, forks a child, sets child vector lengths, calls `load_and_save()`, and stops at breakpoints. The parent waits for the breakpoint, validates current regset values, optionally writes new regset values, continues to the second breakpoint, and finally compares the child-saved memory outputs against expected state.

## Dependencies
Depends on `fp-ptrace.h` for feature and SVCR flags, `fp-ptrace-asm.S` for architectural register load/save, Linux UAPI definitions from `asm/sigcontext.h` and `asm/ptrace.h`, `linux/bits.h`, and `kselftest.h`. Runtime depends on hardware/kernel support for the advertised auxv HWCAP/HWCAP2 features.

## Integration Points
This is the top-level driver for the `fp-ptrace-asm.S` object and exercises the kernel ptrace regset ABI. It also validates compatibility between ptrace regsets and `prctl()` vector-length control.

## Risks
The test matrix is large and hardware-dependent, so plan counts and skips must stay aligned with feature detection. Expected-state generation has many mode-specific rules, especially for streaming mode, FFR availability, ZA disable semantics, and FPMR writable bits. Any UAPI layout change in `user_sve_header`, `user_za_header`, or ZT/FPMR note sizes can cause false failures.

## Test/Build Signals
Uses `ksft_print_header()`, `ksft_set_plan()`, per-case `ksft_test_result()`, and `ksft_print_cnts()`. A successful run requires ptrace, fork, AArch64 vector features as detected, and the linked assembly helper.

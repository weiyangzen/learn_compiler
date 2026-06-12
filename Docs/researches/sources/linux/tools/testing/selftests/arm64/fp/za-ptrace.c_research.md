# Research: sources/linux/tools/testing/selftests/arm64/fp/za-ptrace.c

## Purpose
Ptrace ABI test for SME ZA register state. It verifies setting SME vector length through the ZA regset, disabling ZA by writing only a header, and round-tripping ZA matrix data.

## Important APIs/Data Structures
Uses `struct user_za_header`, `ZA_PT_ZA_OFFSET`, `ZA_PT_SIZE()`, and `ZA_PT_ZA_SIZE()`. `get_za()` dynamically grows a buffer based on returned `za->size`; `set_za()` writes a supplied header/payload. `TEST_VQ_MAX` bounds the tested vector lengths.

## Control Flow
The child requests tracing and stops. The parent attaches, then iterates VQ values from minimum through `TEST_VQ_MAX`. For each requested VL it compares ptrace-set behavior against `prctl(PR_SME_SET_VL)` support. Supported VLs run no-data disable tests and random ZA data set/get tests; unsupported VLs produce skips for payload tests.

## Dependencies
Depends on ptrace, SME HWCAP2, `asm/sigcontext.h`, `asm/ptrace.h`, `sys/prctl.h`, and `kselftest.h`.

## Integration Points
Focuses on `NT_ARM_ZA`, complementing the broader mixed-register `fp-ptrace.c` test and the standalone ZA context-switch stress test.

## Risks
There is an apparent assignment in `ksft_test_result(new_za->vl = prctl_vl, ...)`, which means the reported condition is the assigned value rather than an equality comparison. Buffer size calculations are VL-sensitive and must remain aligned with UAPI macros.

## Test/Build Signals
Skips with a one-test plan when SME is absent. Otherwise sets `EXPECTED_TESTS` and reports VL, disabled-ZA, and data-match results.

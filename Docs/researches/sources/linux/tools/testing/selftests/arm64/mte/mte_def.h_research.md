# Research: sources/linux/tools/testing/selftests/arm64/mte/mte_def.h

## Purpose

`sources/linux/tools/testing/selftests/arm64/mte/mte_def.h` provides local MTE constants and bit-manipulation macros so the selftests can build even when host headers lack newer arm64 definitions.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `SEGV_MTEAERR`
- `SEGV_MTESERR`
- `PROT_MTE`
- `HWCAP2_MTE`
- `PR_MTE_TCF_SHIFT`
- `PR_MTE_TCF_NONE`
- `PR_MTE_TCF_SYNC`
- `PR_MTE_TCF_ASYNC`
- `PR_MTE_TAG_SHIFT`
- `MT_TAG_SHIFT`
- `MT_TAG_MASK`
- `MT_FREE_TAG`

## Control Flow

Control flow follows the MTE kselftest pattern: setup checks hardware capabilities and saves process state, tests switch tagged-address mode with `prctl()`, allocate/tag memory, perform an access, let the signal handler record expected faults, and then restore process mode before reporting.

## Dependencies

It depends on the local MTE headers and kselftest support plus includes no direct C includes in this assembly/helper file.

## Integration Points

It integrates with the sibling MTE tests through `mte_common_util.h`, `mte_def.h`, the assembly helpers in `mte_helper.S`, and kselftest result accounting.

## Risks

The main risks are arm64 feature skew, async fault timing, incorrect PC adjustment in signal handlers, unaligned tag granules, stale local UAPI constants, and leaked process MTE state after failures.

## Test and Build Signals

Test/build signals include successful arm64 selftest compilation with `+memtag` assembly support, kselftest PASS/SKIP/FAIL counts, correct HWCAP-based skips, and expected SIGSEGV/SIGBUS `si_code` values.

# Research: sources/linux/tools/testing/selftests/arm64/mte/check_tags_inclusion.c

## Purpose

`sources/linux/tools/testing/selftests/arm64/mte/check_tags_inclusion.c` checks that the MTE tag inclusion mask passed through `prctl()` controls which allocation tags can be generated and that generated tags still fault outside their valid range.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `verify_mte_pointer_validity`
- `check_single_included_tags`
- `check_multiple_included_tags`
- `check_all_included_tags`
- `check_none_included_tags`
- `main`
- `_GNU_SOURCE`
- `BUFFER_SIZE`
- `RUNS`
- `MTE_LAST_TAG_MASK`

## Control Flow

Control flow follows the MTE kselftest pattern: setup checks hardware capabilities and saves process state, tests switch tagged-address mode with `prctl()`, allocate/tag memory, perform an access, let the signal handler record expected faults, and then restore process mode before reporting.

## Dependencies

It depends on the local MTE headers and kselftest support plus includes <errno.h>, <signal.h>, <stdio.h>, <stdlib.h>, <string.h>, <ucontext.h>, <sys/wait.h>, "kselftest.h", "mte_common_util.h", "mte_def.h".

## Integration Points

It integrates with the sibling MTE tests through `mte_common_util.h`, `mte_def.h`, the assembly helpers in `mte_helper.S`, and kselftest result accounting.

## Risks

The main risks are arm64 feature skew, async fault timing, incorrect PC adjustment in signal handlers, unaligned tag granules, stale local UAPI constants, and leaked process MTE state after failures.

## Test and Build Signals

Test/build signals include successful arm64 selftest compilation with `+memtag` assembly support, kselftest PASS/SKIP/FAIL counts, correct HWCAP-based skips, and expected SIGSEGV/SIGBUS `si_code` values.

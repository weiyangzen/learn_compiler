# Research: sources/linux/tools/testing/selftests/arm64/mte/check_prctl.c

## Purpose

`sources/linux/tools/testing/selftests/arm64/mte/check_prctl.c` validates the `PR_SET_TAGGED_ADDR_CTRL` and `PR_GET_TAGGED_ADDR_CTRL` ABI combinations for normal MTE, sync/async tag checking, and store-only tag checks.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `set_tagged_addr_ctrl`
- `get_tagged_addr_ctrl`
- `check_basic_read`
- `set_mode_test`
- `main`
- `mte_mode`
- `AT_HWCAP3`

## Control Flow

Control flow follows the MTE kselftest pattern: setup checks hardware capabilities and saves process state, tests switch tagged-address mode with `prctl()`, allocate/tag memory, perform an access, let the signal handler record expected faults, and then restore process mode before reporting.

## Dependencies

It depends on the local MTE headers and kselftest support plus includes <stdbool.h>, <stdio.h>, <string.h>, <sys/auxv.h>, <sys/prctl.h>, <asm/hwcap.h>, "kselftest.h".

## Integration Points

It integrates with the sibling MTE tests through `mte_common_util.h`, `mte_def.h`, the assembly helpers in `mte_helper.S`, and kselftest result accounting.

## Risks

The main risks are arm64 feature skew, async fault timing, incorrect PC adjustment in signal handlers, unaligned tag granules, stale local UAPI constants, and leaked process MTE state after failures.

## Test and Build Signals

Test/build signals include successful arm64 selftest compilation with `+memtag` assembly support, kselftest PASS/SKIP/FAIL counts, correct HWCAP-based skips, and expected SIGSEGV/SIGBUS `si_code` values.

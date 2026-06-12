# Research: sources/linux/tools/testing/selftests/arm64/mte/check_user_mem.c

## Purpose

`sources/linux/tools/testing/selftests/arm64/mte/check_user_mem.c` checks kernel user-memory accesses through `read`, `write`, `readv`, and `writev` when the user buffer contains deliberately mismatched MTE tags.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `check_usermem_access_fault`
- `format_test_name`
- `main`
- `test_type`
- `_GNU_SOURCE`
- `TEST_NAME_MAX`

## Control Flow

Control flow follows the MTE kselftest pattern: setup checks hardware capabilities and saves process state, tests switch tagged-address mode with `prctl()`, allocate/tag memory, perform an access, let the signal handler record expected faults, and then restore process mode before reporting.

## Dependencies

It depends on the local MTE headers and kselftest support plus includes <assert.h>, <errno.h>, <fcntl.h>, <signal.h>, <stdlib.h>, <stdio.h>, <string.h>, <ucontext.h>, <unistd.h>, <sys/uio.h>, <sys/mman.h>, "kselftest.h", "mte_common_util.h", "mte_def.h".

## Integration Points

It integrates with the sibling MTE tests through `mte_common_util.h`, `mte_def.h`, the assembly helpers in `mte_helper.S`, and kselftest result accounting.

## Risks

The main risks are arm64 feature skew, async fault timing, incorrect PC adjustment in signal handlers, unaligned tag granules, stale local UAPI constants, and leaked process MTE state after failures.

## Test and Build Signals

Test/build signals include successful arm64 selftest compilation with `+memtag` assembly support, kselftest PASS/SKIP/FAIL counts, correct HWCAP-based skips, and expected SIGSEGV/SIGBUS `si_code` values.

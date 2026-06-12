# Research: sources/linux/tools/testing/selftests/arm64/mte/check_mmap_options.c

## Purpose

`sources/linux/tools/testing/selftests/arm64/mte/check_mmap_options.c` exercises MTE behavior across anonymous and file-backed mappings, direct `PROT_MTE` mmap, post-mmap `mprotect(PROT_MTE)`, private/shared mappings, PSTATE.TCO, address tag exposure, and store-only mode.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `check_mte_memory`
- `check_anonymous_memory_mapping`
- `check_file_memory_mapping`
- `check_clear_prot_mte_flag`
- `main`
- `check_mmap_testcase`
- `mte_mem_check_type`
- `mte_tag_op_type`
- `_GNU_SOURCE`
- `RUNS`
- `UNDERFLOW`
- `OVERFLOW`

## Control Flow

Control flow follows the MTE kselftest pattern: setup checks hardware capabilities and saves process state, tests switch tagged-address mode with `prctl()`, allocate/tag memory, perform an access, let the signal handler record expected faults, and then restore process mode before reporting.

## Dependencies

It depends on the local MTE headers and kselftest support plus includes <assert.h>, <errno.h>, <fcntl.h>, <signal.h>, <stdio.h>, <stdlib.h>, <string.h>, <ucontext.h>, <sys/mman.h>, <sys/stat.h>, <sys/types.h>, "kselftest.h", "mte_common_util.h", "mte_def.h".

## Integration Points

It integrates with the sibling MTE tests through `mte_common_util.h`, `mte_def.h`, the assembly helpers in `mte_helper.S`, and kselftest result accounting.

## Risks

The main risks are arm64 feature skew, async fault timing, incorrect PC adjustment in signal handlers, unaligned tag granules, stale local UAPI constants, and leaked process MTE state after failures.

## Test and Build Signals

Test/build signals include successful arm64 selftest compilation with `+memtag` assembly support, kselftest PASS/SKIP/FAIL counts, correct HWCAP-based skips, and expected SIGSEGV/SIGBUS `si_code` values.

# Research: sources/linux/tools/testing/selftests/arm64/mte/mte_common_util.c

## Purpose

`sources/linux/tools/testing/selftests/arm64/mte/mte_common_util.c` implements the shared MTE selftest harness for feature probing, signal handling, tag insertion/removal, memory allocation, prctl mode switching, and setup restoration.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `mte_default_handler`
- `mte_register_signal`
- `mte_wait_after_trig`
- `mte_clear_tags`
- `__mte_free_memory_range`
- `mte_free_memory_tag_range`
- `mte_free_memory`
- `mte_initialize_current_context`
- `mte_switch_mode`
- `mte_default_setup`
- `mte_restore_setup`
- `create_temp_file`

## Control Flow

Control flow follows the MTE kselftest pattern: setup checks hardware capabilities and saves process state, tests switch tagged-address mode with `prctl()`, allocate/tag memory, perform an access, let the signal handler record expected faults, and then restore process mode before reporting.

## Dependencies

It depends on the local MTE headers and kselftest support plus includes <fcntl.h>, <sched.h>, <signal.h>, <stdio.h>, <stdlib.h>, <time.h>, <unistd.h>, <linux/auxvec.h>, <sys/auxv.h>, <sys/mman.h>, <sys/prctl.h>, <asm/hwcap.h>, "kselftest.h", "mte_common_util.h", "mte_def.h".

## Integration Points

It integrates with the sibling MTE tests through `mte_common_util.h`, `mte_def.h`, the assembly helpers in `mte_helper.S`, and kselftest result accounting.

## Risks

The main risks are arm64 feature skew, async fault timing, incorrect PC adjustment in signal handlers, unaligned tag granules, stale local UAPI constants, and leaked process MTE state after failures.

## Test and Build Signals

Test/build signals include successful arm64 selftest compilation with `+memtag` assembly support, kselftest PASS/SKIP/FAIL counts, correct HWCAP-based skips, and expected SIGSEGV/SIGBUS `si_code` values.

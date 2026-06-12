# Research: sources/linux/tools/testing/selftests/proc/proc-maps-race.c

## Purpose
Race/stress test for `/proc/<pid>/maps` and PROCMAP_QUERY consistency while a child process concurrently splits, resizes, and remaps VMAs.

## Important APIs/Data Structures
Important C entry points/helpers: `read_two_pages`, `copy_first_line`, `copy_last_line`, `read_boundary_lines`, `wait_for_state`, `signal_state`, `stop_vma_modifier`, `print_first_lines`, `print_last_lines`, `print_boundaries`, `print_boundaries_on`, `report_test_start`; plus 18 more. Includes: `kselftest_harness.h`, `errno.h`, `fcntl.h`, `pthread.h`, `stdbool.h`, `stdio.h`, `stdlib.h`, `string.h`, `unistd.h`, `linux/fs.h`; plus 5 more. Defines/constants: `_GNU_SOURCE`, `LINE_MAX_SIZE`. Kernel/libc calls visible in source: `open`, `read`, `lseek`, `mmap`, `mremap`, `mprotect`, `munmap`, `fork`, `ioctl`, `waitpid`, `clock_gettime`.

## Control Flow
Control flow is organized by kselftest harness fixtures/tests: setup prepares kernel objects or process state, each TEST/TEST_F exercises one ABI path, and harness teardown or process exit reports the result.

## Dependencies
kselftest harness, procfs runtime files, memory-management syscalls, pthread support.

## Integration Points
Integrated into the procfs selftest suite built by `tools/testing/selftests/proc/Makefile`, targeting procfs ABI and namespace-sensitive behavior.

## Risks
procfs formatting changes can break exact string comparisons; timing-sensitive loops can expose scheduling-dependent behavior.

## Test/Build Signals
Build signal is successful compilation against `kselftest_harness.h`; runtime signal is harness PASS/FAIL/SKIP output and process exit status.

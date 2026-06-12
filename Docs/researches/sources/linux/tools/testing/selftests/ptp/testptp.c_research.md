# Research: sources/linux/tools/testing/selftests/ptp/testptp.c

## Purpose
Userspace PTP clock exerciser for capabilities, external timestamping, periodic output, pin configuration, clock adjustments, PPS, and system/PHC offset sampling.

## Important APIs/Data Structures
Important C entry points/helpers: `clock_adjtime`, `show_flag_test`, `do_flag_test`, `get_clockid`, `ppb_to_scaled_ppm`, `pctns`, `usage`, `main`. Includes: `errno.h`, `fcntl.h`, `inttypes.h`, `math.h`, `signal.h`, `stdio.h`, `stdlib.h`, `string.h`, `sys/ioctl.h`, `sys/mman.h`; plus 8 more. Defines/constants: `_GNU_SOURCE`, `__SANE_USERSPACE_TYPES__`, `DEVICE`, `ADJ_SETOFFSET`, `CLOCK_INVALID`, `NSEC_PER_SEC`, `CLOCKFD`. Kernel/libc calls visible in source: `open`, `read`, `ioctl`, `clock_gettime`.

## Control Flow
Control flow enters `main()`, performs focused setup, executes the proc/prctl/ptrace/PTP operation under test, checks results with assertions or explicit return codes, and exits 0 on success.

## Dependencies
PTP hardware clock device/tooling.

## Integration Points
Integrated into `tools/testing/selftests/ptp`, combining the `testptp` utility with shell-level PHC validation.

## Risks
timing-sensitive loops can expose scheduling-dependent behavior.

## Test/Build Signals
Build signal is successful compilation by the relevant selftest Makefile; runtime exit 0 means pass and assertion failures or nonzero exits indicate regressions.

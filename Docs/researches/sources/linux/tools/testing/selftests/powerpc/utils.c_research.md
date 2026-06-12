# Research: sources/linux/tools/testing/selftests/powerpc/utils.c

## Purpose
Shared utility implementation for PowerPC selftests: file I/O, parsing, auxv, CPU affinity, perf event helpers, MMU detection, and signal handler stacking. This file has 644 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `read_file`, `read_file_alloc`, `write_file`, `read_auxv`, `read_debugfs_file`, `write_debugfs_file`, `validate_int_parse`, `parse_bounded_int`, `parse_bounded_uint`, `parse_intmax`, `parse_uintmax`, `parse_int`, `parse_uint`, `parse_long`, `parse_ulong`, `read_long`, `read_ulong`, `write_long`. Data structures: `utsname`, `perf_event_attr`, `sigaction`, `sigaction`, `sigaction`, `sigaction`, `sigaction`. Key macros/constants: `_GNU_SOURCE`.

## Control Flow
installs signal handlers to inspect or perturb ucontext and restart behavior; programs perf events and reads counters around the workload.

## Dependencies
Explicit includes/imports: `elf.h`, `errno.h`, `fcntl.h`, `inttypes.h`, `limits.h`, `link.h`, `sched.h`, `stdio.h`, `stdlib.h`, `string.h`, `sys/ioctl.h`, `sys/stat.h`. No additional local dependencies beyond the selftest framework are visible in this file.

## Integration Points
Integrates broadly across PowerPC selftests through `utils.h`; callers rely on its consistent return-code, errno, perf, CPU-affinity, and signal-handler conventions.

## Risks
perf counter availability, privilege policy, and PMU event choice can change measured results; signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations.

## Test/Build Signals
The binary returns zero on success and nonzero on failed checks; printed diagnostics identify the failed condition. Feature probes may skip on unsupported hardware or kernel configuration. Counter deltas are part of the correctness signal, not just performance measurements.

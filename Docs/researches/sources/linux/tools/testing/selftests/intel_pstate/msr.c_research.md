# Research: sources/linux/tools/testing/selftests/intel_pstate/msr.c

## Purpose

`msr.c` is a small Intel P-state helper that reads MSR `0x199` (`MSR_IA32_PERF_CTL`) for a selected CPU and prints the raw value for the shell test table.

## Important APIs and Data Structures

- The single command-line argument is parsed as a CPU number.
- The program opens `/dev/cpu/<cpu>/msr` read-only.
- `pread(fd, &msr, sizeof(msr), 0x199)` reads the target MSR.
- The raw result is printed as `msr 0x199: 0x%llx`.

## Control Flow

The program validates argument count and parse errno, opens the target MSR file, reads offset `0x199`, prints the value, and exits. Parse failures and open failures return nonzero status. The read return value is not checked.

## Dependencies

It depends on x86 MSR device support under `/dev/cpu`, adequate permissions, standard POSIX file APIs, and the kernel exposing `MSR_IA32_PERF_CTL`.

## Integration Points

`run.sh` calls `./msr 0` during each frequency-limit test and appends the output to `/tmp/result.<freq>`. The Makefile builds this helper only for x86 alongside `aperf`.

## Risks

The helper always reads only the CPU requested by the caller; `run.sh` uses CPU 0 as a representative value. It does not validate `pread()` success, so a failed read can leave an uninitialized or stale-looking printed value. It returns ordinary failure rather than kselftest skip when the MSR device cannot be opened.

## Test/Build Signals

Successful execution prints one `msr 0x199:` line. Open failures print `Failed to open` with `perror()`. A successful Intel P-state selftest build produces this binary on x86.

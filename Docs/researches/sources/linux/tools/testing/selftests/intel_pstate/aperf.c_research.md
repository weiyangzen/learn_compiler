# Research: sources/linux/tools/testing/selftests/intel_pstate/aperf.c

## Purpose

`aperf.c` is a helper for the Intel P-state selftest. It pins itself to one CPU, applies a floating-point workload, reads TSC/APERF/MPERF model-specific registers before and after the workload, and prints runtime plus an estimated frequency.

## Important APIs and Data Structures

- Constants `MSEC_PER_SEC` and `NSEC_PER_MSEC` convert `CLOCK_MONOTONIC` timestamps to milliseconds.
- The CPU argument selects `/dev/cpu/<cpu>/msr`.
- `sched_setaffinity()` pins execution to the target CPU.
- `pread()` reads MSR offsets `0x10` for TSC, `0xe7` for APERF, and `0xe8` for MPERF.
- A long `sqrt(i)` loop creates CPU load.
- `KSFT_SKIP` from `kselftest.h` is returned when the MSR device cannot be opened.

## Control Flow

The program validates that exactly one CPU number was provided, opens that CPU's MSR device, pins to the CPU, captures time and initial MSR values, runs the workload, captures time and final MSR values, computes deltas, and prints `runTime:` and `freq:`. Argument parse errors, affinity failures, and clock failures return ordinary failure status; missing MSR device returns kselftest skip.

## Dependencies

The helper depends on x86 MSR device files, the `msr` kernel driver or equivalent `/dev/cpu/*/msr` support, root or sufficient permissions, libm for `sqrt()`, scheduler affinity APIs, `CLOCK_MONOTONIC`, and `kselftest.h`.

## Integration Points

`run.sh` launches one `aperf` process per CPU while frequency limits are being changed. The Makefile links this helper with `-lm` and only generates it for x86. Its output can be used by humans, while the script primarily uses the workload side effect.

## Risks

The code does not check every `pread()` return value, so unavailable or partial MSR reads could produce misleading calculations. The APERF and MPERF `sizeof()` arguments are swapped in two reads but both target same-sized `long long` variables, making it harmless for current types but fragile if refactored. The workload duration is fixed by loop count and can vary widely across CPUs.

## Test/Build Signals

Successful execution prints two lines beginning `runTime:` and `freq:`. Failure to open `/dev/cpu/<cpu>/msr` prints the errno string and returns `KSFT_SKIP`. Build success requires libm linkage through the Intel P-state Makefile.

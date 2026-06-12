# Research: sources/linux/tools/perf/trace/beauty/sched_policy.c

## Purpose
Formats scheduler policy values, including `SCHED_RESET_ON_FORK` flag bits.

## Important APIs/Data Structures
Provides `SCA_SCHED_POLICY` through `syscall_arg__scnprintf_sched_policy`, a policy-name array, and fallback definitions for `SCHED_DEADLINE` and `SCHED_RESET_ON_FORK`.

## Control Flow
The formatter separates low policy bits using `SCHED_POLICY_MASK`, prints the policy name or hex value, then appends recognized policy flags and unknown leftovers.

## Dependencies
Depends on `<sched.h>` and Linux scheduler policy numeric conventions.

## Integration Points
Used by perf trace for scheduler syscalls that pass policy values.

## Risks
The fixed mask and local fallback constants must track kernel behavior. A policy value above `SCHED_DEADLINE` prints numerically.

## Test/Build Signals
Build signal is compilation on libc headers missing newer scheduler constants. Runtime signal is readable policy names and reset-on-fork flag display.

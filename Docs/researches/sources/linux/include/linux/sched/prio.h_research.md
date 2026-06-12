# Research: sources/linux/include/linux/sched/prio.h

## Purpose
Defines scheduler priority and nice-value constants plus conversions among nice, static priority, and rlimit-style priority.

## Important APIs/Data Structures
Defines `MAX_NICE`, `MIN_NICE`, `NICE_WIDTH`, `MAX_RT_PRIO`, `MAX_DL_PRIO`, `MAX_PRIO`, `DEFAULT_PRIO`, `NICE_TO_PRIO()`, `PRIO_TO_NICE()`, `nice_to_rlimit()`, and `rlimit_to_nice()`.

## Control Flow
Nice values in [-20, 19] map linearly to static priority range `[MAX_RT_PRIO, MAX_PRIO)`, where lower numeric priority means higher scheduling priority. Rlimit conversion reverses nice ordering into [1, 40].

## Dependencies
No external includes; consumed by `linux/sched.h`, RT, deadline, and scheduler policy code.

## Integration Points
Core scheduler classes, syscall policy handling, resource limit checks, and user-visible nice interfaces share these constants.

## Risks
Priority values are inverted, so arithmetic mistakes can reverse priority meaning. Deadline priority uses `MAX_DL_PRIO` as a boundary below RT priorities.

## Test/Build Signals
Build-only for macro users plus runtime nice/rlimit conversion tests through scheduler syscalls and priority reporting.

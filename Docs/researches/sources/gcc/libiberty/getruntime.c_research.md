# Research: sources/gcc/libiberty/getruntime.c

## Purpose
Returns accumulated process runtime, preferably CPU time, in microseconds.

## Important APIs/Data Structures
Exports `get_run_time(void)`. No custom data structures are introduced beyond temporary `struct rusage` or `struct tms`.

## Control Flow
The function chooses the best available timing source at compile time: `getrusage` first, then `times`, and finally `clock`. Each result is normalized into microseconds before returning.

## Dependencies
Depends on `config.h`, `libiberty.h`, and timing-related system headers such as `sys/resource.h`, `sys/times.h`, `time.h`, and `unistd.h`.

## Integration Points
Useful for profiling or reporting elapsed compilation work without binding callers to a specific host timing API.

## Risks
Fallback precision and semantics vary: some paths report CPU time while the weakest path effectively reports clock ticks since process start. Overflow or granularity issues are possible on long-running processes or unusual `CLOCKS_PER_SEC` values.

## Test/Build Signals
No self-test exists. The important signal is correct compile-time selection of the best timer on each target.

# Research: sources/linux/lib/percpu_test.c

## Purpose
`percpu_test.c` is a load-time self-test module for per-CPU arithmetic helpers, especially signed and unsigned add/subtract behavior.

## Important APIs/Data Structures
- `long_counter` and `ulong_counter` are per-CPU test variables.
- `CHECK()` compares a native local variable and the current CPU's per-CPU value against an expected result.
- `percpu_test_init()` runs the full test sequence and returns `-EAGAIN` to unload immediately.

## Control Flow
Module init disables preemption, performs a sequence of signed and unsigned additions, subtractions, decrement operations, and return-value operations against native variables and per-CPU variables, then reenables preemption. Each step emits `WARN()` if the native value or per-CPU value diverges from expectation.

## Dependencies
The module depends on per-CPU operation macros, preemption control, warning/logging infrastructure, and module init/exit support.

## Integration Points
It validates low-level per-CPU primitives used by broader per-CPU code, including `percpu_counter.c` and many kernel subsystems.

## Risks
The test is architecture-sensitive because signed overflow and unsigned wrap expectations are tied to kernel/compiler behavior. Returning `-EAGAIN` intentionally fails module load to unload the module, which can look like a failure to automation that does not understand the convention.

## Test/Build Signals
Expected runtime output is "percpu test start" followed by "percpu test done" with no warnings, then module load returning `-EAGAIN`. Build coverage must include module support and per-CPU helper definitions.


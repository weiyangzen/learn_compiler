# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/static_linked.c

## Purpose
This file tests a statically linked BPF object that combines code/data from multiple compilation units. It verifies that initialized rodata values flow through linked BPF logic and produce expected data outputs.

## Important APIs/data structures
The generated `test_static_linked` skeleton exposes `rodata` inputs `rovar1` and `rovar2` and `data` outputs `var1` and `var2`. The harness uses skeleton open/load/attach/destroy APIs and assertion helpers.

## Control flow
`test_static_linked()` opens the skeleton, sets rodata inputs to 1 and 4 before load, loads and attaches the program, triggers execution with `usleep(1)`, and asserts that `var1` and `var2` equal calculations combining values from the statically linked BPF units.

## Dependencies
Dependencies include correct static linking of the companion BPF object, generated skeleton support, and a probe or tracepoint that runs during the sleep trigger.

## Integration points
The file is a user-space validation harness for BPF static linking and skeleton data section access. It integrates rodata initialization before load with runtime data-section result checks after attach.

## Risks
The trigger is indirect and timing-based. If static-link symbol resolution or data section layout changes, the expected arithmetic results can fail even though the harness code is unchanged.

## Test/build signals
Passing signals are successful skeleton open/load/attach and final values `var1 == 7` and `var2 == 23`.

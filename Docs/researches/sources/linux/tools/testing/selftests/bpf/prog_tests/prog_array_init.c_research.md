# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/prog_array_init.c

## Purpose
This test verifies initialization of a program array map and tail-call execution after skeleton load.

## Important APIs/data structures
- `test_prog_array_init()` uses `test_prog_array_init.skel.h`.
- `skel->rodata->my_pid` filters execution to the current process.
- `skel->links.entry` attaches the entry program to raw tracepoint `sys_enter`.

## Control flow
The skeleton is opened, current PID is written to rodata, the object is loaded, the `entry` program is attached to `sys_enter`, and `usleep(1)` triggers the raw tracepoint. The test asserts `skel->bss->value == 42`, indicating the initialized program array/tail call path executed as expected.

## Dependencies
Requires generated skeleton, raw tracepoint attach support, and BPF-side program array initialization.

## Integration points
The user-space harness only sets rodata and reads BSS; map initialization and tail-call logic are in the BPF program.

## Risks
The tracepoint trigger is implicit via `usleep(1)`. The expected value is a fixed BPF-side contract.

## Test/build signals
Pass requires open/load/attach success and BSS `value` equal to `42` after the trigger.

# Research: sources/linux/tools/testing/selftests/sched_ext/exit.c

## Purpose
Runs the BPF scheduler-exit test across all defined exit points.

## Important APIs/Data Structures
Uses generated `exit` skeleton, `enum exit_test_case`, rodata `exit_point`, UEI polling, and `struct scx_test`.

## Control Flow
For each exit test case, run opens a fresh skeleton, initializes compatibility, writes the chosen exit point, loads and attaches struct_ops, waits until UEI leaves `SCX_EXIT_NONE`, verifies kind `SCX_EXIT_UNREG_BPF`, exit code equal to the test case, and message text equal to the code string, then destroys link and skeleton.

## Dependencies
Depends on libbpf, generated skeleton, `exit_test.h`, and `scx_test.h`.

## Integration Points
Registered as `exit` in the sched_ext runner and paired with `exit.bpf.c`.

## Risks
Busy polling UEI can hang if the selected callback never runs. The expected message format is tightly coupled to the BPF macro.

## Test/Build Signals
Pass is every enum case producing the expected UEI report.

# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/subprogs_extable.c

## Purpose
This file tests BPF subprogram exception-table behavior through a module-triggered read path. It verifies that at least one attached BPF program runs when the test module read is triggered.

## Important APIs/data structures
The generated `test_subprogs_extable` skeleton exposes BSS field `triggered`. The harness uses skeleton open/load/attach/detach/destroy APIs and `trigger_module_test_read(read_sz)`.

## Control flow
`test_subprogs_extable()` loads the skeleton, attaches it, triggers a module read of size 456, asserts `triggered` is nonzero, detaches, and destroys the skeleton.

## Dependencies
Dependencies include generated skeleton support, `bpf_testmod` availability for `trigger_module_test_read`, and the BPF-side exception-table scenario encoded in the companion object.

## Integration points
The file is a small user-space harness around BPF exception-table handling in subprograms. It integrates with the shared module-test trigger used by other BPF selftests.

## Risks
If `bpf_testmod` is unavailable or the trigger path changes, the program may not run. The test only checks that something ran, so detailed failure localization is in the companion BPF program or verifier output.

## Test/build signals
Passing signals are successful skeleton load and attach, successful `trigger_module_test_read(456)`, and `triggered != 0`.

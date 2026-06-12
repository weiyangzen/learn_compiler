# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/stack_var_off.c

## Purpose
This file tests BPF stack reads and writes through offsets that are not statically known. The expected result proves that the verifier and runtime handle variable stack offsets in the companion BPF program.

## Important APIs/data structures
The generated `test_stack_var_off` skeleton exposes BSS fields `test_pid`, `input`, and `probe_res`. The harness uses `test_stack_var_off__open_and_load`, `test_stack_var_off__attach`, `usleep`, and assertion helpers from `test_progs.h`.

## Control flow
`test_stack_var_off()` opens and loads the skeleton, stores the current PID so the BPF probe ignores other tasks, seeds two input values, attaches the probe, and triggers execution by sleeping briefly. It then checks that `probe_res` equals `42`, the value the BPF program should retrieve through variable-offset stack access.

## Dependencies
Dependencies are the generated skeleton, a companion BPF program that attaches to a probe triggered during `usleep`, and normal BPF selftest assertion infrastructure.

## Integration points
The file is a minimal user-space harness around a verifier/runtime feature in the BPF object. BSS is the sole control and result channel between user space and the BPF program.

## Risks
Because the trigger is `usleep(1)`, the test assumes the attached probe runs during that sleep path and that PID filtering is correct. If the companion program's attachment point changes, the trigger may stop exercising the stack access.

## Test/build signals
Passing signals are successful skeleton open/load/attach and `probe_res == 42`. Build requires `test_stack_var_off.skel.h` generation.

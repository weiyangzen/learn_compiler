# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/task_kfunc.c

## Purpose
This file tests task-related BPF kfuncs, including acquire/release patterns, task lookup by PID/current task, map interactions, trusted walked tasks, CO-RE flavor relocation, virtual PID behavior in a new PID namespace, and negative verifier cases.

## Important APIs/data structures
It uses `task_kfunc_success` and `task_kfunc_failure` skeletons. Helpers include `open_load_task_kfunc_skel()`, `run_success_test()`, `run_vpid_test()`, and `run_vpid_success_test()`. The test uses `fork`, `waitpid`, `clone(CLONE_NEWPID)`, `bpf_object__find_program_by_name`, `bpf_program__attach`, and `bpf_prog_test_run_opts`.

## Control flow
For each normal success program, the harness loads a skeleton configured with current PID, attaches the named program, forks and waits for a child to trigger task lifecycle hooks, and checks BSS error state. For virtual PID programs, it clones a child into a new PID namespace, expects the child to run as PID 1, runs the named program directly, and reports failure via process exit status. Finally, generated failure tests run through `RUN_TESTS`.

## Dependencies
Dependencies include task kfunc kernel support, PID namespace support and permissions, generated success/failure skeletons, fork/clone availability, and libbpf tracing attach support.

## Integration points
The file connects BPF task kfunc verifier/runtime behavior to real process lifecycle events and namespace semantics. BSS error codes are the communication channel from BPF to user space.

## Risks
PID namespace creation may be restricted by environment. The success path assumes child fork/wait triggers the attached program. Exit-code encoding in the vpid helper must stay aligned with assertions.

## Test/build signals
Passing signals are zero BSS errors before and after fork/wait for every success case, zero exit status from vpid namespace children, and expected results from the generated failure skeleton suite.

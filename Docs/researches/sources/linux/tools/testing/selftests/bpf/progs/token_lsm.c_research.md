# Research: sources/linux/tools/testing/selftests/bpf/progs/token_lsm.c

## Purpose
This program tests LSM hooks used by BPF token authorization. It lets the selftest allow or reject token capability checks and BPF commands for a selected process.

## Important APIs and Data Structures
Globals `my_pid`, `reject_capable`, and `reject_cmd` control policy decisions. The LSM entry points are `token_capable(struct bpf_token *token, int cap)` and `token_cmd(struct bpf_token *token, enum bpf_cmd cmd)`. The main helper is `bpf_get_current_pid_tgid`.

## Control Flow
Each LSM program checks whether the current process id matches `my_pid`. If it does, the program returns the configured rejection flag for the relevant hook; otherwise it returns zero to allow the operation.

## Dependencies
The source depends on `vmlinux.h` definitions for `struct bpf_token` and `enum bpf_cmd`, plus LSM BPF attachment support.

## Integration Points
Userspace writes globals before attempting token operations. The LSM hooks integrate with kernel BPF command authorization and provide deterministic pass/fail control.

## Risks
PID filtering must match the process executing token operations. Incorrect global setup can make the test appear permissive because nonmatching processes return allow.

## Test/Build Signals
Correct behavior is successful LSM program load and predictable rejection when `reject_capable` or `reject_cmd` is set for `my_pid`.

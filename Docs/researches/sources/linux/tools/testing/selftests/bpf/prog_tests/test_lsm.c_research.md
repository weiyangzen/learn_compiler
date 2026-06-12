# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_lsm.c

## Purpose
This file tests BPF LSM program attachment, repeated attach/detach cycles, enforcement behavior, copy-from-user corner cases, and tail-call verifier constraints for LSM programs.

## Important APIs/data structures
It uses `lsm` and `lsm_tailcall` skeletons. Helper functions include `stack_mprotect()` for triggering an mprotect denial and `exec_cmd()` for triggering bprm hooks. BSS counters `bprm_count`, `mprotect_count`, and `copy_test` are runtime signals.

## Control flow
`test_test_lsm()` runs `lsm_basic` and `lsm_tailcall`. The basic path opens/loads the skeleton, calls `test_lsm()` twice, attaches all programs, checks that explicit reattachment of an already linked program fails, runs `/bin/true`, attempts executable stack `mprotect`, performs invalid `setdomainname` syscalls for copy tests, detaches, and clears counters. The tailcall path loads a skeleton and verifies expected success/failure updating a program array with LSM program fds.

## Dependencies
Dependencies include BPF LSM support, `lsm.skel.h`, `lsm_tailcall.skel.h`, `mprotect`, `fork/exec/wait`, and syscall availability.

## Integration points
The file integrates with Linux security hooks, skeleton attach/detach mechanics, and verifier rules around LSM program arrays.

## Risks
Behavior depends on BPF LSM being enabled and permission to attach LSM programs. The tailcall assertions encode subtle verifier expectations where one map update should fail and another should succeed.

## Test/build signals
Successful runs show attach success, duplicate attach rejection, expected hook counters, `EPERM` for stack mprotect, copy-test count of three, and expected tail-call map update outcomes.

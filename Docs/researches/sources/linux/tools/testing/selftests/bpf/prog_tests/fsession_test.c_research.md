# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fsession_test.c

## Purpose
Tests fentry/fexit session attachment behavior, including basic attach, detach/reattach, and cookie handling.

## Important APIs/Data Structures
Uses `fsession_test.skel.h`, `fsession_test__open/load/attach/detach/destroy()`, `bpf_prog_test_run_opts()`, and BSS result fields treated as an array of `__u64` flags.

## Control Flow
`check_result()` runs skeleton program `test1`, expects zero retval, then verifies every BSS result slot is set to one. Subtests cover first attach, detach plus reset and second attach, and a cookie case where one program is disabled and corresponding BSS flags are manually satisfied.

## Dependencies
Requires kernel fsession support; load returning `-EOPNOTSUPP` is treated as a skip.

## Integration Points
Connects libbpf skeleton attach/detach mechanics with BPF session probes and BPF program test-run triggers.

## Risks
The all-fields BSS check is compact but brittle if unrelated BSS fields are added to the skeleton. Unsupported kernels skip only after load.

## Test/Build Signals
Passing signals are successful load/attach, zero test-run retval, every expected BSS flag equal to one, and successful reattach after explicit detach and BSS reset.

# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/map_ops.c

## Purpose
Validates BPF map operation helpers for update/delete, queue/stack push-peek-pop, and map iteration error handling.

## Important APIs/data structures
Uses `test_map_ops.skel.h`, syscall trigger helpers (`getpid`, `getppid`, `getuid`, `geteuid`, `getgid`, `gettid`, `getpgid`), skeleton rodata `pid`, and BSS `err` to receive BPF helper return codes.

## Control flow
`setup()` opens, loads, and attaches the skeleton with the current pid. Each subtest triggers specific syscalls that the BPF program maps to an operation. Update/delete checks initial insert, duplicate insert `-EEXIST`, delete success, and second delete `-ENOENT`. Push/peek/pop checks full and empty queue errors. For-each checks one visited element and `-EINVAL` for invalid flags.

## Dependencies
Requires the generated skeleton and trace/syscall attachment points encoded in the BPF object.

## Integration points
Host code drives BPF helper calls indirectly through syscalls and validates kernel helper return codes exposed in BSS.

## Risks
The mapping from syscall to operation lives in the BPF object; changing attach points requires keeping trigger helpers synchronized. Expected errno values are part of the helper API contract.

## Test/build signals
Passing signals are BSS `err` matching zero or the exact expected errno after each trigger.

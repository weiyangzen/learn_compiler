# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_bpf_syscall_macro.c

## Purpose
This file validates BPF syscall argument extraction macros, including normal `PT_REGS_PARM*`, CO-RE variants, `BPF_KPROBE_SYSCALL`, and six-argument syscall handling. It uses `prctl()` and an intentionally failing `splice()` call as controlled syscall inputs.

## Important APIs/data structures
The generated `bpf_syscall_macro` skeleton exposes rodata `filter_pid` and BSS fields for captured syscall arguments. The test uses `prctl()` for five arguments and `splice()` for six arguments, with `loff_t` pointers used to validate pointer argument capture. Architecture-specific handling checks that x86_64 cannot use the plain fourth register macro for syscall arg4 from `cx`.

## Control flow
`test_bpf_syscall_macro()` opens the skeleton, sets `filter_pid` to the current process, loads and attaches kprobes, invokes `prctl()` with known values, and checks captured normal, CO-RE, and `BPF_KPROBE_SYSCALL` fields. It then calls `splice(-42, ...)`, expects `-EBADF`, and checks all six captured splice arguments. The skeleton is destroyed on cleanup.

## Dependencies
The test depends on kprobe attachment support, syscall ABI details, `bpf_syscall_macro.skel.h`, and availability of `prctl()` and `splice()`. It includes `fcntl.h`, `sys/prctl.h`, and `test_progs.h`.

## Integration points
It connects BPF macro implementations with real syscall entry register state and validates architecture-specific behavior from user space. The `filter_pid` rodata prevents unrelated process syscalls from affecting BSS results.

## Risks
Expected arg4 behavior is conditional for x86_64 and may need updates for other ABI-specific quirks. Kprobe symbol availability or syscall wrapper differences can affect attachment. Pointer value checks assume user-space addresses can be compared exactly as captured `__u64`.

## Test/build signals
Passing requires skeleton open/load/attach, exact captured argument fields, expected x86_64 arg4 mismatch for the wrong macro, expected `splice()` failure, and exact six-argument capture. Build requires the generated syscall macro skeleton.

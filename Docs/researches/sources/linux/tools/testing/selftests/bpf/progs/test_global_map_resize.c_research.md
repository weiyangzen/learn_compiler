# Research: sources/linux/tools/testing/selftests/bpf/progs/test_global_map_resize.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_global_map_resize.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `bss_array_sum@tp/syscalls/sys_enter_getpid`, `data_array_sum@tp/syscalls/sys_enter_getuid`, `BPF_PROG@struct_ops/test_1`; data types `struct bpf_testmod_ops`.

## Control Flow

Control enters through `bss_array_sum` attached at `tp/syscalls/sys_enter_getpid`; `data_array_sum` attached at `tp/syscalls/sys_enter_getuid`; `BPF_PROG` attached at `struct_ops/test_1`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_get_current_pid_tgid`, `bpf_get_smp_processor_id`; extern kernel symbols or kfunc declarations `__kconfig`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tp/syscalls/sys_enter_getpid`, `tp/syscalls/sys_enter_getuid`, `struct_ops/test_1`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

# Research: sources/linux/tools/testing/selftests/bpf/progs/test_ns_current_pid_tgid.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_ns_current_pid_tgid.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `tp_handler@?tracepoint/syscalls/sys_enter_nanosleep`, `cgroup_bind4@?cgroup/bind4`, `sk_msg@?sk_msg`; maps `sock_map` (BPF_MAP_TYPE_SOCKMAP; max 2; key __u32; value __u32); data types `struct bpf_pidns_info`, `struct bpf_sock_addr`. The program contexts covered are tracepoint context, cgroup hook context, SK_MSG verdict context.

## Control Flow

Control enters through `tp_handler` attached at `?tracepoint/syscalls/sys_enter_nanosleep`; `cgroup_bind4` attached at `?cgroup/bind4`; `sk_msg` attached at `?sk_msg`. The entry points delegate to local helpers such as `get_pid_tgid` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<stdint.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_get_ns_current_pid_tgid`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `sock_map`.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `?tracepoint/syscalls/sys_enter_nanosleep`, `?cgroup/bind4`, `?sk_msg`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

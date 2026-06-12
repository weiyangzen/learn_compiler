# Research: sources/linux/tools/testing/selftests/bpf/progs/test_lookup_and_delete.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_lookup_and_delete.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `bpf_lookup_and_delete_test@tp/syscalls/sys_enter_getpgid`; maps `hash_map` (BPF_MAP_TYPE_HASH; max 2; key __u64; value __u64)`.

## Control Flow

Control enters through `bpf_lookup_and_delete_test` attached at `tp/syscalls/sys_enter_getpgid`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_lookup_and_delete_test`, `bpf_get_current_pid_tgid`, `bpf_map_update_elem`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `hash_map`; local include files connect this object to shared selftest fixtures.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tp/syscalls/sys_enter_getpgid`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

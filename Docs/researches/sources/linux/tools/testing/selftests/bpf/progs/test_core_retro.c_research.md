# Research: sources/linux/tools/testing/selftests/bpf/progs/test_core_retro.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_core_retro.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `handle_sys_enter@tp/raw_syscalls/sys_enter`; maps `exp_tgid_map` (BPF_MAP_TYPE_ARRAY; max 1; key int; value int); `results` (BPF_MAP_TYPE_ARRAY; max 1; key int; value int); data types `struct task_struct`.

## Control Flow

Control enters through `handle_sys_enter` attached at `tp/raw_syscalls/sys_enter`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`; BPF helpers `bpf_get_current_task`, `bpf_get_current_pid_tgid`, `bpf_map_lookup_elem`, `bpf_map_update_elem`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `exp_tgid_map`, `results`.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tp/raw_syscalls/sys_enter`; map creation with the declared types and sizes; CO-RE/BTF relocations resolving to the expected booleans, sizes, or field offsets; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

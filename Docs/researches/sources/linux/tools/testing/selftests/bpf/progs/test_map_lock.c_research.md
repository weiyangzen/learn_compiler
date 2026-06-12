# Research: sources/linux/tools/testing/selftests/bpf/progs/test_map_lock.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_map_lock.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `bpf_map_lock_test@cgroup/skb`; maps `hash_map` (BPF_MAP_TYPE_HASH; max 1; key __u32; value struct hmap_elem); `array_map` (BPF_MAP_TYPE_ARRAY; max 1; key int; value struct array_elem); data types `struct hmap_elem`, `struct bpf_spin_lock`, `struct array_elem`; key macros/constants `VAR_NUM`. The program contexts covered are cgroup hook context.

## Control Flow

Control enters through `bpf_map_lock_test` attached at `cgroup/skb`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<linux/version.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_map_lock_test`, `bpf_get_prandom_u32`, `bpf_map_lookup_elem`, `bpf_spin_lock`, `bpf_spin_unlock`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `hash_map`, `array_map`.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `cgroup/skb`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

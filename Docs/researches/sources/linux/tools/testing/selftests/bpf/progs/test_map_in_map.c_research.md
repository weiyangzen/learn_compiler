# Research: sources/linux/tools/testing/selftests/bpf/progs/test_map_in_map.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_map_in_map.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `xdp_mimtest0@xdp`; maps `mim_array` (BPF_MAP_TYPE_ARRAY_OF_MAPS; max 1; key __u32; value __u32); `mim_hash` (BPF_MAP_TYPE_HASH_OF_MAPS; max 1; key int; value __u32); data types `struct perf_event_array`. The program contexts covered are XDP packet-processing context.

## Control Flow

Control enters through `xdp_mimtest0` attached at `xdp`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<linux/bpf.h>`, `<linux/types.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_map_lookup_elem`, `bpf_map_update_elem`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `mim_array`, `mim_hash`.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `xdp`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

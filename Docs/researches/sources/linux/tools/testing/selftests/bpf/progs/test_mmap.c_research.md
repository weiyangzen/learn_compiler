# Research: sources/linux/tools/testing/selftests/bpf/progs/test_mmap.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_mmap.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `test_mmap@raw_tracepoint/sys_enter`; maps `rdonly_map` (BPF_MAP_TYPE_ARRAY; key __u32; value char); `data_map` (BPF_MAP_TYPE_ARRAY; key __u32; value __u64)`. The program contexts covered are raw tracepoint context, tracepoint context.

## Control Flow

Control enters through `test_mmap` attached at `raw_tracepoint/sys_enter`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<stdint.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_map_update_elem`, `bpf_map_lookup_elem`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `rdonly_map`, `data_map`.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `raw_tracepoint/sys_enter`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

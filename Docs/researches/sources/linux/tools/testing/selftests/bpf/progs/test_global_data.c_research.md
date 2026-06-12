# Research: sources/linux/tools/testing/selftests/bpf/progs/test_global_data.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_global_data.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `load_static_data@tc`; maps `result_number` (BPF_MAP_TYPE_ARRAY; max 11; key __u32; value __u64); `result_string` (BPF_MAP_TYPE_ARRAY; max 5; key __u32); `result_struct` (BPF_MAP_TYPE_ARRAY; max 5; key __u32; value struct foo); data types `struct foo`; key macros/constants `test_reloc`. The program contexts covered are traffic-control classifier/action context.

## Control Flow

Control enters through `load_static_data` attached at `tc`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<linux/pkt_cls.h>`, `<string.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_map_update_elem`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `result_number`, `result_string`, `result_struct`.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tc`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

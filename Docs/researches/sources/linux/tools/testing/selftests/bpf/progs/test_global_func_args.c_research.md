# Research: sources/linux/tools/testing/selftests/bpf/progs/test_global_func_args.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_global_func_args.c` is a BPF selftest source whose purpose is to exercise BPF verifier handling of global subprogram calls, argument passing, stack use, and invalid call patterns. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `test_cls@cgroup_skb/ingress`; maps `values` (BPF_MAP_TYPE_ARRAY; max 7; key __u32; value int); data types `struct S`. The program contexts covered are cgroup hook context.

## Control Flow

Control enters through `test_cls` attached at `cgroup_skb/ingress`. The entry points delegate to local helpers such as `save_value`, `foo`, `bar`, `baz` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_map_update_elem`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `values`.

## Risks

Small verifier rule changes around global subprogram calls, scalar bounds, context arguments, or stack depth can change whether the program is accepted map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `cgroup_skb/ingress`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

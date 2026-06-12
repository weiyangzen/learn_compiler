# Research: sources/linux/tools/testing/selftests/bpf/progs/test_global_func9.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_global_func9.c` is a BPF selftest source whose purpose is to exercise BPF verifier handling of global subprogram calls, argument passing, stack use, and invalid call patterns. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include declared sections `.maps`, `cgroup_skb/ingress`; maps `map` (BPF_MAP_TYPE_ARRAY; max 1; key __u32; value struct S); data types `struct S`, `struct C`, `enum E`; callable helpers `foo`, `bar`, `baz`, `qux`, `quux`, `quuz`, `global_func9`. The program contexts covered are cgroup hook context.

## Control Flow

There is no direct SEC-attached entry point in this file; instead, callable helpers such as `foo`, `bar`, `baz`, `qux`, `quux`, `quuz`, `global_func9` are compiled into or linked with BPF programs that drive the test.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`; local selftest headers `bpf_misc.h`; BPF helpers `bpf_get_prandom_u32`, `bpf_map_lookup_elem`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `map`; local include files connect this object to shared selftest fixtures.

## Risks

Small verifier rule changes around global subprogram calls, scalar bounds, context arguments, or stack depth can change whether the program is accepted map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `.maps`, `cgroup_skb/ingress`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space.

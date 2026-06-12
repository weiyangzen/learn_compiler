# Research: sources/linux/tools/testing/selftests/bpf/progs/test_global_func10.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_global_func10.c` is a BPF selftest source whose purpose is to exercise BPF verifier handling of global subprogram calls, argument passing, stack use, and invalid call patterns. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `__msg@cgroup_skb/ingress`; data types `struct Small`, `struct Big`. The program contexts covered are cgroup hook context.

## Control Flow

Control enters through `__msg` attached at `cgroup_skb/ingress`. The entry points delegate to local helpers such as `foo`, `global_func10` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`; local selftest headers `bpf_misc.h`; BPF helpers `bpf_get_prandom_u32`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Small verifier rule changes around global subprogram calls, scalar bounds, context arguments, or stack depth can change whether the program is accepted. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `cgroup_skb/ingress`; helper return values and side effects matching assertions in user space.

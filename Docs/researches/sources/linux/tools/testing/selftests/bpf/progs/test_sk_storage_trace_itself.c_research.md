# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sk_storage_trace_itself.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sk_storage_trace_itself.c` is a BPF selftest source whose purpose is to exercise sockmap, sockhash, socket lookup, or socket storage BPF program behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@fentry/bpf_sk_storage_free`; maps `sk_stg_map` (BPF_MAP_TYPE_SK_STORAGE; key int; value int); data types `struct sock`. The program contexts covered are fentry trampoline context.

## Control Flow

Control enters through `BPF_PROG` attached at `fentry/bpf_sk_storage_free`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_sk_storage_get`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `sk_stg_map`.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `fentry/bpf_sk_storage_free`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

# Research: sources/linux/tools/testing/selftests/bpf/progs/test_pinning.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_pinning.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include declared sections `.maps`, `license`; maps `pinmap` (BPF_MAP_TYPE_ARRAY; max 1; key __u32; value __u64); `nopinmap` (BPF_MAP_TYPE_HASH; max 1; key __u32; value __u64); `nopinmap2` (BPF_MAP_TYPE_HASH; max 1; key __u32; value __u64).

## Control Flow

The file is mostly declarative; control flow is supplied by the including or loading harness, which uses these declarations to exercise BPF object loading behavior.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `pinmap`, `nopinmap`, `nopinmap2`.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `.maps`; map creation with the declared types and sizes; GPL license metadata enabling GPL-only helpers where used.

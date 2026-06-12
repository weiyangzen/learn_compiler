# Research: sources/linux/tools/testing/selftests/bpf/progs/test_deny_namespace.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_deny_namespace.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@lsm.s/userns_create`; data types `struct cred`. The program contexts covered are LSM hook context.

## Control Flow

Control enters through `BPF_PROG` attached at `lsm.s/userns_create`. The main signal is verifier acceptance/rejection or mutation of global data visible through the skeleton.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<errno.h>`, `<linux/capability.h>`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `lsm.s/userns_create`; CO-RE/BTF relocations resolving to the expected booleans, sizes, or field offsets; GPL license metadata enabling GPL-only helpers where used.

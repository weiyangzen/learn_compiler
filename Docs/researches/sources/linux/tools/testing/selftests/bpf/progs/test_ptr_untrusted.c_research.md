# Research: sources/linux/tools/testing/selftests/bpf/progs/test_ptr_untrusted.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_ptr_untrusted.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@lsm.s/bpf`, `BPF_PROG@raw_tracepoint`; data types `union bpf_attr`. The program contexts covered are LSM hook context, raw tracepoint context, tracepoint context.

## Control Flow

Control enters through `BPF_PROG` attached at `lsm.s/bpf`; `BPF_PROG` attached at `raw_tracepoint`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_tracing.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_copy_from_user`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `lsm.s/bpf`, `raw_tracepoint`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

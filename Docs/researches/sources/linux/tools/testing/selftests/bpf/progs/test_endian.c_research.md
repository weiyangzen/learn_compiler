# Research: sources/linux/tools/testing/selftests/bpf/progs/test_endian.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_endian.c` is a BPF selftest source whose purpose is to verify endian conversion helpers and compiler lowering in BPF code. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `sys_enter@raw_tp/sys_enter`; key macros/constants `IN16`, `IN32`, `IN64`.

## Control Flow

Control enters through `sys_enter` attached at `raw_tp/sys_enter`. The main signal is verifier acceptance/rejection or mutation of global data visible through the skeleton.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`; local selftest headers `vmlinux.h`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `raw_tp/sys_enter`; GPL license metadata enabling GPL-only helpers where used.

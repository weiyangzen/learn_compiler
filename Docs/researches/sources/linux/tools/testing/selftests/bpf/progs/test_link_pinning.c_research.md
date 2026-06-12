# Research: sources/linux/tools/testing/selftests/bpf/progs/test_link_pinning.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_link_pinning.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `raw_tp_prog@raw_tp/sys_enter`, `tp_btf_prog@tp_btf/sys_enter`. The program contexts covered are BTF tracepoint context.

## Control Flow

Control enters through `raw_tp_prog` attached at `raw_tp/sys_enter`; `tp_btf_prog` attached at `tp_btf/sys_enter`. The main signal is verifier acceptance/rejection or mutation of global data visible through the skeleton.

## Dependencies

It depends on kernel/libbpf headers `<stdbool.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `raw_tp/sys_enter`, `tp_btf/sys_enter`; GPL license metadata enabling GPL-only helpers where used.

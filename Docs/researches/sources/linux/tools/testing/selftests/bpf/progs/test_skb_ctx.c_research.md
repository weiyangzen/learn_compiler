# Research: sources/linux/tools/testing/selftests/bpf/progs/test_skb_ctx.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_skb_ctx.c` is a BPF selftest source whose purpose is to exercise verifier-safe context and packet metadata access patterns. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `process@tc`. The program contexts covered are traffic-control classifier/action context.

## Control Flow

Control enters through `process` attached at `tc`. The main signal is verifier acceptance/rejection or mutation of global data visible through the skeleton.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`; local selftest headers `bpf_compiler.h`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Packet parsing must keep every header access guarded by `data_end` checks because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tc`; GPL license metadata enabling GPL-only helpers where used.

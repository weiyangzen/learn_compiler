# Research: sources/linux/tools/testing/selftests/bpf/verifier/ctx_sk_lookup.c

## Purpose
This file validates verifier access rules for `struct bpf_sk_lookup` context. It confirms which context fields allow 1-, 2-, 4-, and 8-byte reads, and rejects invalid oversized, unaligned, out-of-bounds, or write accesses.

## Important APIs/Data Structures
The tests use `offsetof(struct bpf_sk_lookup, ...)`, `BPF_LDX_MEM`, `BPF_STX_MEM`, `BPF_PROG_TYPE_SK_LOOKUP`, `BPF_SK_LOOKUP`, `.expected_attach_type`, `.flags = F_NEEDS_EFFICIENT_UNALIGNED_ACCESS`, and expected `invalid bpf_context access` diagnostics.

## Control Flow
The positive case performs a long sequence of reads from context fields such as family, protocol, local/remote addresses, ports, ingress ifindex, and `sk`, using valid widths and offsets. Negative cases isolate invalid access shapes one at a time: 8-byte reads from narrower fields, partial reads of pointer-like `sk`, reads past the context end, unaligned reads, and writes of all common widths.

## Dependencies
The file depends on the verifier's context-access table for SK_LOOKUP programs and the C layout of `struct bpf_sk_lookup` as seen by the test build.

## Integration Points
It directly tests the SK_LOOKUP program-type integration layer, where generic load/store instructions are interpreted against a structured context instead of arbitrary memory.

## Risks
Field layout changes or access-policy changes can legitimately alter offsets or allowed widths. Tests using efficient unaligned access flags depend on architecture capability assumptions in the harness.

## Test/Build Signals
The aggregate valid-read case must accept for `BPF_PROG_TYPE_SK_LOOKUP` with `BPF_SK_LOOKUP`. Invalid cases should reject with `invalid bpf_context access`.

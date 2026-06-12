# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_lwt.c

## Purpose
This file checks verifier access rules for lightweight tunnel program types. It distinguishes direct packet reads, direct packet writes, head adjustment, and `__sk_buff` context-field availability across `lwt_in`, `lwt_out`, and `lwt_xmit`.

## Important APIs/Data Structures
The programs use `SEC("lwt_in")`, `SEC("lwt_out")`, `SEC("lwt_xmit")`, and a few socket-section negative context-access fixtures. They read `struct __sk_buff` fields `data`, `data_end`, and `tc_classid` by offset and call `bpf_skb_change_head` for headroom adjustment.

## Control Flow
The first three tests bounds-check packet data and then attempt a direct packet write; only `LWT_XMIT` is expected to allow it. The next group performs direct packet reads for all LWT directions, plus an overlapping-bound check for a 16-bit load. The headroom test calls `bpf_skb_change_head` twice. The final cases reject `tc_classid` full and half loads for LWT contexts.

## Dependencies
The fixture depends on verifier context-access tables for LWT program types, packet pointer bounds checking, helper availability for `bpf_skb_change_head`, and byte-order-dependent offsets for half-load rejection.

## Integration Points
It integrates with the BPF verifier selftest harness as converted verifier cases. The section name is central: each program type selects a different packet write policy and context layout.

## Risks
The file is vulnerable to accidental section mismatch; a socket-section context test does not exercise LWT attach behavior even though its description names LWT. Context field policy or helper availability changes can alter expected outcomes.

## Test/Build Signals
Expected failures include `cannot write into packet` and `invalid bpf_context access`. Successful loads return zero for direct packet reads, `LWT_XMIT` writes, overlapping checks, and `bpf_skb_change_head` use.

# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_ktls.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_ktls.c` is a BPF selftest source whose purpose is to exercise sockmap, sockhash, socket lookup, or socket storage BPF program behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `prog_sk_policy@sk_msg`, `prog_sk_policy_redir@sk_msg`, `prog_skb_verdict_pass@sk_skb/verdict`; maps `sock_map` (BPF_MAP_TYPE_SOCKMAP; max 20; key int; value int); `sock_map_verdict` (BPF_MAP_TYPE_SOCKMAP; max 2; key int; value int)`. The program contexts covered are SK_MSG verdict context, sockmap/SK_SKB stream context.

## Control Flow

Control enters through `prog_sk_policy` attached at `sk_msg`; `prog_sk_policy_redir` attached at `sk_msg`; `prog_skb_verdict_pass` attached at `sk_skb/verdict`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`; BPF helpers `bpf_msg_cork_bytes`, `bpf_msg_push_data`, `bpf_msg_pop_data`, `bpf_msg_apply_bytes`, `bpf_msg_redirect_map`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `sock_map`, `sock_map_verdict`.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `sk_msg`, `sk_msg`, `sk_skb/verdict`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

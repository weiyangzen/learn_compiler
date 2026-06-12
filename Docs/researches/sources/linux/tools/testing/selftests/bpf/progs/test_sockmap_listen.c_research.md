# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_listen.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_listen.c` is a BPF selftest source whose purpose is to exercise sockmap, sockhash, socket lookup, or socket storage BPF program behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `prog_stream_parser@sk_skb/stream_parser`, `prog_stream_verdict@sk_skb/stream_verdict`, `prog_skb_verdict@sk_skb`, `prog_msg_verdict@sk_msg`, `prog_reuseport@sk_reuseport`; maps `sock_map` (BPF_MAP_TYPE_SOCKMAP; max 2; key __u32; value __u64); `nop_map` (BPF_MAP_TYPE_SOCKMAP; max 2; key __u32; value __u64); `sock_hash` (BPF_MAP_TYPE_SOCKHASH; max 2; key __u32; value __u64); `verdict_map` (BPF_MAP_TYPE_ARRAY; max 2; key int; value unsigned int); `parser_map` (BPF_MAP_TYPE_ARRAY; max 1; key int; value int)`. The program contexts covered are sockmap/SK_SKB stream context, SK_MSG verdict context, SO_REUSEPORT selection context.

## Control Flow

Control enters through `prog_stream_parser` attached at `sk_skb/stream_parser`; `prog_stream_verdict` attached at `sk_skb/stream_verdict`; `prog_skb_verdict` attached at `sk_skb`; `prog_msg_verdict` attached at `sk_msg`; `prog_reuseport` attached at `sk_reuseport`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<errno.h>`, `<stdbool.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_map_lookup_elem`, `bpf_sk_redirect_map`, `bpf_sk_redirect_hash`, `bpf_msg_redirect_map`, `bpf_msg_redirect_hash`, `bpf_sk_select_reuseport`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `sock_map`, `nop_map`, `sock_hash`, `verdict_map`, `parser_map`.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `sk_skb/stream_parser`, `sk_skb/stream_verdict`, `sk_skb`, `sk_msg`, `sk_reuseport`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

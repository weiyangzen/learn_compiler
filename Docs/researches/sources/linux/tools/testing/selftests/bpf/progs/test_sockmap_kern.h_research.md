# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_kern.h

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_kern.h` is a BPF selftest source whose purpose is to share sockmap test programs and helper logic included by multiple sockmap variants. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `bpf_prog1@sk_skb/stream_parser`, `bpf_prog2@sk_skb/stream_verdict`, `bpf_prog3@sk_skb/stream_verdict`, `bpf_sockmap@sockops`, `bpf_prog4@sk_msg`, `bpf_prog6@sk_msg`, `bpf_prog8@sk_msg`, `bpf_prog9@sk_msg`, `bpf_prog10@sk_msg`; maps `sock_map` (TEST_MAP_TYPE; max 20); `sock_map_txmsg` (TEST_MAP_TYPE; max 20); `sock_map_redir` (TEST_MAP_TYPE; max 20); `sock_apply_bytes` (BPF_MAP_TYPE_ARRAY; max 1; key int; value int); `sock_cork_bytes` (BPF_MAP_TYPE_ARRAY; max 1; key int; value int); `sock_bytes` (BPF_MAP_TYPE_ARRAY; max 6; key int; value int); `sock_redir_flags` (BPF_MAP_TYPE_ARRAY; max 1; key int; value int); `sock_skb_opts` (BPF_MAP_TYPE_ARRAY; max 3; key int; value int); and 1 more; data types `struct bpf_sock_ops`. The program contexts covered are sockmap/SK_SKB stream context, socket-ops context, SK_MSG verdict context.

## Control Flow

The header is consumed by companion BPF programs at compile time. Its inline helpers or macros are expanded into caller programs, so execution flow is driven by the including test while this file contributes reusable computation and data declarations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<string.h>`, `<linux/bpf.h>`, `<linux/if_ether.h>`, `<linux/if_packet.h>`, `<linux/ip.h>`, `<linux/ipv6.h>`, `<linux/in.h>`, and 6 more; local selftest headers `bpf_misc.h`; BPF helpers `bpf_prog1`, `bpf_map_lookup_elem`, `bpf_prog2`, `bpf_sk_redirect_map`, `bpf_sk_redirect_hash`, `bpf_write_pass`, `bpf_skb_pull_data`, `bpf_prog3`, `bpf_skb_adjust_room`, `bpf_sockmap`, `bpf_sock_map_update`, `bpf_sock_hash_update`, and 13 more.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `sock_map`, `sock_map_txmsg`, `sock_map_redir`, `sock_apply_bytes`, `sock_cork_bytes`, `sock_bytes`, `sock_redir_flags`, `sock_skb_opts`, and 1 more; local include files connect this object to shared selftest fixtures; including BPF sources receive the shared inline code and declarations at compile time.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful inclusion by dependent BPF objects without duplicate definitions or verifier regressions; expected attachment or test-run behavior for sections `sk_skb/stream_parser`, `sk_skb/stream_verdict`, `sk_skb/stream_verdict`, `sockops`, `sk_msg`, `sk_msg`, `sk_msg`, `sk_msg`, and 1 more; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

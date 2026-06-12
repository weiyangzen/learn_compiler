# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_drop_prog.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_drop_prog.c` is a BPF selftest source whose purpose is to exercise sockmap, sockhash, socket lookup, or socket storage BPF program behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `prog_skb_verdict@sk_skb`; maps `sock_map_rx` (BPF_MAP_TYPE_SOCKMAP; max 20; key int; value int); `sock_map_tx` (BPF_MAP_TYPE_SOCKMAP; max 20; key int; value int); `sock_map_msg` (BPF_MAP_TYPE_SOCKMAP; max 20; key int; value int). The program contexts covered are sockmap/SK_SKB stream context.

## Control Flow

Control enters through `prog_skb_verdict` attached at `sk_skb`. The main signal is verifier acceptance/rejection or mutation of global data visible through the skeleton.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `sock_map_rx`, `sock_map_tx`, `sock_map_msg`.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `sk_skb`; map creation with the declared types and sizes; GPL license metadata enabling GPL-only helpers where used.

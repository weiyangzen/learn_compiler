# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_change_tail.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_change_tail.c` is a BPF selftest source whose purpose is to exercise sockmap, sockhash, socket lookup, or socket storage BPF program behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `prog_skb_verdict@sk_skb`; maps `sock_map_rx` (BPF_MAP_TYPE_SOCKMAP; max 1; key int; value int)`; key macros/constants `PAGE_SIZE`, `BPF_SKB_MAX_LEN`. The program contexts covered are sockmap/SK_SKB stream context.

## Control Flow

Control enters through `prog_skb_verdict` attached at `sk_skb`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_skb_pull_data`, `bpf_skb_change_tail`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `sock_map_rx`; local include files connect this object to shared selftest fixtures.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `sk_skb`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

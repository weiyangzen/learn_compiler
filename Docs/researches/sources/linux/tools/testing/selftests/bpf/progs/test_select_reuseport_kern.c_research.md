# Research: sources/linux/tools/testing/selftests/bpf/progs/test_select_reuseport_kern.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_select_reuseport_kern.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `_select_by_skb_data@sk_reuseport`; maps `outer_map` (BPF_MAP_TYPE_ARRAY_OF_MAPS; max 1; key __u32; value __u32); `result_map` (BPF_MAP_TYPE_ARRAY; max NR_RESULTS; key __u32; value __u32); `tmp_index_ovr_map` (BPF_MAP_TYPE_ARRAY; max 1; key __u32; value int); `linum_map` (BPF_MAP_TYPE_ARRAY; max 1; key __u32; value __u32); `data_check_map` (BPF_MAP_TYPE_ARRAY; max 1; key __u32; value struct data_check); data types `struct data_check`, `struct cmd`, `enum result`, `struct iphdr`, `struct ipv6hdr`, `struct tcphdr`, `struct udphdr`; key macros/constants `offsetof`, `GOTO_DONE`. The program contexts covered are SO_REUSEPORT selection context.

## Control Flow

Control enters through `_select_by_skb_data` attached at `sk_reuseport`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/in.h>`, `<linux/ip.h>`, `<linux/ipv6.h>`, `<linux/tcp.h>`, `<linux/udp.h>`, `<linux/bpf.h>`, `<linux/types.h>`, `<linux/if_ether.h>`, and 2 more; local selftest headers `test_select_reuseport_common.h`; BPF helpers `bpf_htons`, `bpf_skb_load_bytes_relative`, `bpf_skb_load_bytes`, `bpf_map_lookup_elem`, `bpf_sk_select_reuseport`, `bpf_map_update_elem`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `outer_map`, `result_map`, `tmp_index_ovr_map`, `linum_map`, `data_check_map`; local include files connect this object to shared selftest fixtures.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `sk_reuseport`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

# Research: sources/linux/tools/testing/selftests/bpf/progs/test_l4lb_noinline_dynptr.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_l4lb_noinline_dynptr.c` is a BPF selftest source whose purpose is to implement a layer-4 load-balancer test program that parses packets, selects real backends, and rewrites forwarding metadata. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `balancer_ingress@tc`; maps `vip_map` (BPF_MAP_TYPE_HASH; max MAX_VIPS; key struct vip; value struct vip_meta); `ch_rings` (BPF_MAP_TYPE_ARRAY; max CH_RINGS_SIZE; key __u32; value __u32); `reals` (BPF_MAP_TYPE_ARRAY; max MAX_REALS; key __u32; value struct real_definition); `stats` (BPF_MAP_TYPE_PERCPU_ARRAY; max MAX_VIPS; key __u32; value struct vip_stats); `ctl_array` (BPF_MAP_TYPE_ARRAY; max CTL_MAP_SIZE; key __u32; value struct ctl_value); data types `struct packet_description`, `struct ctl_value`, `struct vip_meta`, `struct real_definition`, `struct vip_stats`, `struct eth_hdr`, `struct vip`, `struct bpf_dynptr`, `struct ipv6hdr`, `struct icmp6hdr`, `typedef u32`; key macros/constants `__jhash_mix`, `__jhash_final`, `JHASH_INITVAL`, `PCKT_FRAGMENTED`, `IPV4_HDR_LEN_NO_OPT`, `IPV4_PLUS_ICMP_HDR`, `IPV6_PLUS_ICMP_HDR`, `RING_SIZE`, `MAX_VIPS`, `MAX_REALS`, and 6 more. The program contexts covered are traffic-control classifier/action context.

## Control Flow

Control enters through `balancer_ingress` attached at `tc`. The entry points delegate to local helpers such as `rol32`, `jhash`, `__jhash_nwords`, `jhash_2words`, `get_packet_hash`, `get_packet_dst`, `parse_icmpv6`, `parse_icmp`, and 3 more for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<stdbool.h>`, `<string.h>`, `<linux/pkt_cls.h>`, `<linux/bpf.h>`, `<linux/in.h>`, `<linux/if_ether.h>`, `<linux/ip.h>`, and 7 more; local selftest headers `test_iptunnel_common.h`, `bpf_kfuncs.h`; BPF helpers `bpf_map_lookup_elem`, `bpf_dynptr_slice`, `bpf_ntohs`, `bpf_skb_set_tunnel_key`, `bpf_redirect`, `bpf_dynptr_from_skb`, `bpf_dynptr_slice_rdwr`, `bpf_htons`, `bpf_dynptr_write`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `vip_map`, `ch_rings`, `reals`, `stats`, `ctl_array`; local include files connect this object to shared selftest fixtures.

## Risks

Packet parsing must keep every header access guarded by `data_end` checks. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tc`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.

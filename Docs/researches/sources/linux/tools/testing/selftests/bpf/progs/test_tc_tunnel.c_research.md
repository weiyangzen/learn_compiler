# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tc_tunnel.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tc_tunnel.c` implements TC in-place tunnel encapsulation and decapsulation coverage for IPv4, IPv6, GRE, UDP, MPLS, VXLAN, and related room-adjustment paths. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `__encap_ipip_none` (`tc`), `__encap_gre_none` (`tc`), `__encap_gre_mpls` (`tc`), `__encap_gre_eth` (`tc`), `__encap_udp_none` (`tc`), `__encap_udp_mpls` (`tc`), `__encap_udp_eth` (`tc`), `__encap_vxlan_eth` (`tc`), `__encap_sit_none` (`tc`), `__encap_ip6tnl_none` (`tc`), plus 9 more.
- types `vxlanhdr___local`, `gre_hdr`, `l4hdr`, `v4hdr`, `v6hdr`, `ipv6_opt_hdr`.
- helpers/subprograms `set_ipv4_csum`, `__encap_ipv4`, `encap_ipv4`, `__encap_ipv6`, `encap_ipv6_ipip6`, `encap_ipv6`, `decap_internal`, `decap_ipv4`, `decap_ipv6`.
- globals `cfg_port`, `cfg_udp_src`, `mpls_label`, `__license`.
- macros/constants `ETH_P_MPLS_UC`, `ETH_P_TEB`, `MPLS_LS_S_MASK`, `BPF_F_ADJ_ROOM_ENCAP_L2`, `L2_PAD_SZ`, `UDP_PORT`, `MPLS_OVER_UDP_PORT`, `ETH_OVER_UDP_PORT`, `VXLAN_UDP_PORT`, `EXTPROTO_VXLAN`, `VXLAN_FLAGS`, `VNI_ID`, `VXLAN_VNI`, `NEXTHDR_DEST`.

## Control Flow
The executable BPF entry points are `__encap_ipip_none` in `tc`, `__encap_gre_none` in `tc`, `__encap_gre_mpls` in `tc`, `__encap_gre_eth` in `tc`, `__encap_udp_none` in `tc`, `__encap_udp_mpls` in `tc`, `__encap_udp_eth` in `tc`, `__encap_vxlan_eth` in `tc`, `__encap_sit_none` in `tc`, `__encap_ip6tnl_none` in `tc`, plus 9 more section entries. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`; local selftest headers `vmlinux.h`, `bpf_tracing_net.h`, `bpf_compiler.h`; BPF helpers or kfunc-style calls `bpf_htonl`, `bpf_htons`, `bpf_ntohs`, `bpf_skb_adjust_room`, `bpf_skb_load_bytes`, `bpf_skb_store_bytes`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Packet data pointers must be reloaded after helpers that can move skb/xdp data; tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 19 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tunnel_kern.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tunnel_kern.c` implements packet tunnel parsing and rewriting helpers for ipip, ip6, GRE, ERSPAN, VXLAN/Geneve-style encapsulation selftests. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `gre_set_tunnel` (`tc`), `gre_set_tunnel_no_key` (`tc`), `gre_get_tunnel` (`tc`), `ip6gretap_set_tunnel` (`tc`), `ip6gretap_get_tunnel` (`tc`), `erspan_set_tunnel` (`tc`), `erspan_get_tunnel` (`tc`), `ip4ip6erspan_set_tunnel` (`tc`), `ip4ip6erspan_get_tunnel` (`tc`), `vxlan_set_tunnel_dst` (`tc`), plus 21 more.
- maps `local_ip_map` (BPF_MAP_TYPE_ARRAY).
- types `bpf_fou_encap___local`, `bpf_fou_encap_type___local`, `bpf_fou_encap`, `xfrm_state`, `bpf_xfrm_state_opts`, `bpf_tunnel_key`, `erspan_metadata`, `vxlan_metadata`, `local_geneve_opt`, `geneve_opt`, `bpf_xfrm_state`, `ip_esp_hdr`.
- helpers/subprograms `bpf_skb_set_fou_encap`, `bpf_skb_get_fou_encap`, `bpf_xdp_get_xfrm_state`, `bpf_xdp_xfrm_state_release`.
- globals `xfrm_reqid`, `xfrm_spi`, `xfrm_remote_ip`, `xfrm_replay_window`, `_license`.
- macros/constants `log_err`, `VXLAN_UDP_PORT`, `ETH_P_IP`, `PACKET_HOST`, `TUNNEL_CSUM`, `TUNNEL_KEY`, `ASSIGNED_ADDR_VETH1`.

## Control Flow
The executable BPF entry points are `gre_set_tunnel` in `tc`, `gre_set_tunnel_no_key` in `tc`, `gre_get_tunnel` in `tc`, `ip6gretap_set_tunnel` in `tc`, `ip6gretap_get_tunnel` in `tc`, `erspan_set_tunnel` in `tc`, `erspan_get_tunnel` in `tc`, `ip4ip6erspan_set_tunnel` in `tc`, `ip4ip6erspan_get_tunnel` in `tc`, `vxlan_set_tunnel_dst` in `tc`, plus 21 more section entries. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_core_read.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`; local selftest headers `vmlinux.h`, `bpf_kfuncs.h`, `bpf_tracing_net.h`; BPF helpers or kfunc-style calls `bpf_core_enum_value`, `bpf_csum_diff`, `bpf_dynptr_from_xdp`, `bpf_dynptr_slice`, `bpf_htonl`, `bpf_htons`, `bpf_l3_csum_replace`, `bpf_map_lookup_elem`, `bpf_ntohl`, `bpf_ntohs`, `bpf_printk`, `bpf_skb_change_type`, `bpf_skb_get_fou_encap`, `bpf_skb_get_tunnel_key`, `bpf_skb_get_tunnel_opt`, `bpf_skb_get_xfrm_state`, and 6 more.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Dynptr slices and reads require exact size and offset checks or verifier rejection/runtime mismatch is expected; tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 31 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

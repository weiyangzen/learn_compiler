# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tc_dtime.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tc_dtime.c` checks TC delivery-time and departure-time handling, skb timestamp fields, and redirect interactions. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `egress_host` (`tc`), `ingress_host` (`tc`), `ingress_fwdns_prio100` (`tc`), `egress_fwdns_prio100` (`tc`), `ingress_fwdns_prio101` (`tc`), `egress_fwdns_prio101` (`tc`).
- types `in6_addr`.
- helpers/subprograms `inc_dtimes`, `inc_errs`, `skb_proto`, `skb_ns`, `fwdns_clear_dtime`, `bpf_fwd`, `get_proto`, `skb_get_type`.
- globals `IFINDEX_SRC`, `IFINDEX_DST`, `dtimes`, `errs`, `test`, `__license`.
- macros/constants `ctx_ptr`, `ip4_src`, `ip4_dst`, `ip6_src`, `ip6_dst`, `v6_equal`, `EGRESS_ENDHOST_MAGIC`, `INGRESS_FWDNS_MAGIC`, `EGRESS_FWDNS_MAGIC`.

## Control Flow
The executable BPF entry points are `egress_host` in `tc`, `ingress_host` in `tc`, `ingress_fwdns_prio100` in `tc`, `egress_fwdns_prio100` in `tc`, `ingress_fwdns_prio101` in `tc`, `egress_fwdns_prio101` in `tc`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stddef.h`, `stdint.h`, `stdbool.h`, `linux/bpf.h`, `linux/stddef.h`, `linux/pkt_cls.h`, `linux/if_ether.h`, `linux/in.h`, `linux/ip.h`, `linux/ipv6.h`, `linux/tcp.h`, `linux/udp.h`, and 2 more; BPF helpers or kfunc-style calls `bpf_fwd`, `bpf_redirect_neigh`, `bpf_skb_set_tstamp`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 6 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

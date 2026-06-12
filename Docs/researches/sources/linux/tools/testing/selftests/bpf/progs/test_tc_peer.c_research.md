# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tc_peer.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tc_peer.c` tests TC peer-device visibility and skb metadata propagation when traffic crosses veth peers. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `tc_chk` (`tc`), `tc_dst` (`tc`), `tc_src` (`tc`), `tc_dst_l3` (`tc`), `tc_src_l3` (`tc`).
- globals `IFINDEX_SRC`, `IFINDEX_DST`, `src_mac`, `dst_mac`, `__license`.

## Control Flow
The executable BPF entry points are `tc_chk` in `tc`, `tc_dst` in `tc`, `tc_src` in `tc`, `tc_dst_l3` in `tc`, `tc_src_l3` in `tc`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stdint.h`, `stdbool.h`, `linux/bpf.h`, `linux/stddef.h`, `linux/pkt_cls.h`, `linux/if_ether.h`, `linux/ip.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_redirect`, `bpf_redirect_peer`, `bpf_skb_change_head`, `bpf_skb_store_bytes`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Packet data pointers must be reloaded after helpers that can move skb/xdp data; tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 5 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

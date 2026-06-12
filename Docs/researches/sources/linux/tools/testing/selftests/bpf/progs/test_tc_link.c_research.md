# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tc_link.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tc_link.c` is a TC link attachment target used to validate libbpf link lifecycle and ingress/egress execution. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `tc1` (`tc/ingress`), `tc2` (`tc/egress`), `tc3` (`tc/egress`), `tc4` (`tc/egress`), `tc5` (`tc/egress`), `tc6` (`tc/egress`), `tc7` (`tc/ingress`), `tc8` (`tc/egress`).
- types `sk_buff`, `net_device`.
- globals `LICENSE`, `seen_tc1`, `seen_tc2`, `seen_tc3`, `seen_tc4`, `seen_tc5`, `seen_tc6`, `seen_tc7`, `seen_tc8`, `set_type`, `seen_eth`, `seen_host`, `seen_mcast`.

## Control Flow
The executable BPF entry points are `tc1` in `tc/ingress`, `tc2` in `tc/egress`, `tc3` in `tc/egress`, `tc4` in `tc/egress`, `tc5` in `tc/egress`, `tc6` in `tc/egress`, `tc7` in `tc/ingress`, `tc8` in `tc/egress`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stdbool.h`, `linux/bpf.h`, `linux/if_ether.h`, `linux/stddef.h`, `linux/if_packet.h`, `bpf/bpf_endian.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`; BPF helpers or kfunc-style calls `bpf_htons`, `bpf_skb_change_type`, `bpf_skb_load_bytes`, `bpf_skb_store_bytes`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 8 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

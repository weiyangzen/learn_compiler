# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tc_edt.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tc_edt.c` validates TC earliest-departure-time scheduling metadata and clock interactions. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `tc_prog` (`tc`).
- maps `flow_map` (BPF_MAP_TYPE_HASH).
- globals `__license`.
- macros/constants `TIME_HORIZON_NS`, `NS_PER_SEC`, `ECN_HORIZON_NS`.

## Control Flow
The executable BPF entry points are `tc_prog` in `tc`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stdint.h`, `linux/bpf.h`, `linux/if_ether.h`, `linux/stddef.h`, `linux/in.h`, `linux/ip.h`, `linux/pkt_cls.h`, `linux/tcp.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`; BPF helpers or kfunc-style calls `bpf_htons`, `bpf_ktime_get_ns`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_skb_ecn_set_ce`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tc_bpf.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tc_bpf.c` is a compact TC classifier/action test program used to validate basic BPF TC return codes and metadata writes. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `cls` (`tc`), `pkt_ptr` (`tcx/ingress`).

## Control Flow
The executable BPF entry points are `cls` in `tc`, `pkt_ptr` in `tcx/ingress`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`, `linux/if_ether.h`, `linux/ip.h`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above.

## Risks
Tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects.

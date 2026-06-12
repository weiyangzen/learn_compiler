# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tc_change_tail.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tc_change_tail.c` tests TC programs that resize skb tail data and then safely reload packet pointers. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `change_tail` (`tc/ingress`).
- globals `_license`.
- macros/constants `PAGE_SIZE`, `BPF_SKB_MAX_LEN`.

## Control Flow
The executable BPF entry points are `change_tail` in `tc/ingress`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_skb_change_tail`, `bpf_skb_pull_data`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above.

## Risks
Packet data pointers must be reloaded after helpers that can move skb/xdp data; tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

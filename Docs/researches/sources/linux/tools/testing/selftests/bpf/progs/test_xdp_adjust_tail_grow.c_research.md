# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_adjust_tail_grow.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_adjust_tail_grow.c` tests XDP tail growth with bpf_xdp_adjust_tail and subsequent packet-boundary validation. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `_xdp_adjust_tail_grow` (`xdp`).
- types `skb_shared_info`.
- globals `_license`.

## Control Flow
The executable BPF entry points are `_xdp_adjust_tail_grow` in `xdp`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_xdp_adjust_tail`, `bpf_xdp_get_buff_len`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above.

## Risks
Packet data pointers must be reloaded after helpers that can move skb/xdp data; xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

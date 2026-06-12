# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_do_redirect.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_do_redirect.c` tests bpf_redirect and bpf_redirect_map behavior from XDP and records redirect-side state. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `xdp_redirect` (`xdp`), `xdp_count_pkts` (`xdp`), `xdp_redirect_to_111` (`xdp`), `xdp_redirect_to_222` (`xdp`), `tc_count_pkts` (`tc`).
- types `frame_mark`.
- helpers/subprograms `check_pkt`.
- globals `ifindex_out`, `ifindex_in`, `expect_dst`, `pkts_seen_xdp`, `pkts_seen_zero`, `pkts_seen_tc`, `retcode`, `_license`.
- macros/constants `ETH_ALEN`, `HDR_SZ`.

## Control Flow
The executable BPF entry points are `xdp_redirect` in `xdp`, `xdp_count_pkts` in `xdp`, `xdp_redirect_to_111` in `xdp`, `xdp_redirect_to_222` in `xdp`, `tc_count_pkts` in `tc`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_redirect`, `bpf_xdp_adjust_meta`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Packet data pointers must be reloaded after helpers that can move skb/xdp data; xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 5 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

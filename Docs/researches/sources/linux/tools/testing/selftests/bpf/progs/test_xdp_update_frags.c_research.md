# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_update_frags.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_update_frags.c` checks XDP fragmented-buffer update helpers and metadata preservation across frags. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `xdp_adjust_frags` (`version`), `xdp_adjust_frags` (`xdp.frags`).
- globals `_license`.

## Control Flow
The executable BPF entry points are `xdp_adjust_frags` in `version`, `xdp_adjust_frags` in `xdp.frags`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `linux/if_ether.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_xdp_load_bytes`, `bpf_xdp_store_bytes`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above.

## Risks
Xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

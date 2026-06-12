# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_with_devmap_helpers.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_with_devmap_helpers.c` provides XDP DEVMAP helper programs used after devmap redirect. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `xdp_redir_prog` (`xdp`), `xdp_dummy_prog` (`xdp`), `xdp_dummy_dm` (`xdp/devmap`), `xdp_dummy_dm_frags` (`xdp.frags/devmap`).
- maps `dm_ports` (BPF_MAP_TYPE_DEVMAP).
- types `bpf_devmap_val`.
- globals `_license`.

## Control Flow
The executable BPF entry points are `xdp_redir_prog` in `xdp`, `xdp_dummy_prog` in `xdp`, `xdp_dummy_dm` in `xdp/devmap`, `xdp_dummy_dm_frags` in `xdp.frags/devmap`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_redirect_map`, `bpf_trace_printk`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 4 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

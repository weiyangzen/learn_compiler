# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_with_cpumap_frags_helpers.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_with_cpumap_frags_helpers.c` provides XDP CPUMAP fragment-aware helper programs for redirect target execution. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `xdp_dummy_cm` (`xdp/cpumap`), `xdp_dummy_cm_frags` (`xdp.frags/cpumap`).
- maps `cpu_map` (BPF_MAP_TYPE_CPUMAP).
- types `bpf_cpumap_val`.
- globals `_license`.
- macros/constants `IFINDEX_LO`.

## Control Flow
The executable BPF entry points are `xdp_dummy_cm` in `xdp/cpumap`, `xdp_dummy_cm_frags` in `xdp.frags/cpumap`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

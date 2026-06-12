# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_with_cpumap_helpers.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_with_cpumap_helpers.c` provides XDP CPUMAP helper programs used as redirect targets and validates CPU-map context behavior. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `xdp_redir_prog` (`xdp`), `xdp_dummy_prog` (`xdp`), `xdp_dummy_cm` (`xdp/cpumap`), `xdp_dummy_cm_frags` (`xdp.frags/cpumap`).
- maps `cpu_map` (BPF_MAP_TYPE_CPUMAP).
- types `bpf_cpumap_val`.
- globals `redirect_count`, `_license`.
- macros/constants `IFINDEX_LO`.

## Control Flow
The executable BPF entry points are `xdp_redir_prog` in `xdp`, `xdp_dummy_prog` in `xdp`, `xdp_dummy_cm` in `xdp/cpumap`, `xdp_dummy_cm_frags` in `xdp.frags/cpumap`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_get_smp_processor_id`, `bpf_redirect_map`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 4 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

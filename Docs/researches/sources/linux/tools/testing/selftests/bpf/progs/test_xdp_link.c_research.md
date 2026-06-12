# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_link.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_link.c` is a compact XDP link attachment target for libbpf link lifecycle tests. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `xdp_handler` (`xdp`), `tc_handler` (`tc`).
- globals `LICENSE`.

## Control Flow
The executable BPF entry points are `xdp_handler` in `xdp`, `tc_handler` in `tc`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

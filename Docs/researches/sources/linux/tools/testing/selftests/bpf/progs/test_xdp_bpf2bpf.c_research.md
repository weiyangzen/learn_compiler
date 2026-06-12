# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_bpf2bpf.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_bpf2bpf.c` tests BPF-to-BPF subprogram calls from an XDP program and verifies returned actions and counters. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `trace_on_entry` (`fentry/FUNC`), `trace_on_exit` (`fexit/FUNC`).
- maps `perf_buf_map` (BPF_MAP_TYPE_PERF_EVENT_ARRAY).
- types `net_device`, `xdp_rxq_info`, `xdp_buff`, `meta`.
- helpers/subprograms `BPF_PROG`.
- globals `_license`, `test_result_fentry`, `test_result_fexit`.

## Control Flow
The executable BPF entry points are `trace_on_entry` in `fentry/FUNC`, `trace_on_exit` in `fexit/FUNC`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_xdp_get_buff_len`, `bpf_xdp_output`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

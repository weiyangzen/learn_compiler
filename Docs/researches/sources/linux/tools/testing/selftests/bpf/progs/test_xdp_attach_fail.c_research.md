# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_attach_fail.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_attach_fail.c` provides XDP programs expected to fail or exercise attachment edge cases in the harness. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `tp__xdp__bpf_xdp_link_attach_failed` (`tp/xdp/bpf_xdp_link_attach_failed`).
- maps `xdp_errmsg_pb` (BPF_MAP_TYPE_PERF_EVENT_ARRAY).
- types `xdp_errmsg`, `xdp_attach_error_ctx`, `where`.
- globals `LICENSE`.
- macros/constants `ERRMSG_LEN`.

## Control Flow
The executable BPF entry points are `tp__xdp__bpf_xdp_link_attach_failed` in `tp/xdp/bpf_xdp_link_attach_failed`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_perf_event_output`, `bpf_probe_read_kernel_str`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps; some behavior is intentionally negative or regression-oriented; a successful load/run can indicate a broken test expectation.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is the expected negative or regression outcome asserted by the user-space selftest; the object declares a GPL license section for helpers that require GPL-compatible programs.

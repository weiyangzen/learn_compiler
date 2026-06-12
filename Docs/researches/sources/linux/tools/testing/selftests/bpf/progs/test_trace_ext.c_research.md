# Research: sources/linux/tools/testing/selftests/bpf/progs/test_trace_ext.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_trace_ext.c` tests BPF program extension and freplace-style tracing integration against a base trace target. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `test_pkt_md_access_new` (`freplace/test_pkt_md_access`).
- globals `ext_called`, `_license`.

## Control Flow
The executable BPF entry points are `test_pkt_md_access_new` in `freplace/test_pkt_md_access`. Control is event-driven from tracing/probe attachment sections and primarily records arguments, cookies, return values, or counters for user-space assertions.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `stdbool.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`, `bpf/bpf_tracing.h`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

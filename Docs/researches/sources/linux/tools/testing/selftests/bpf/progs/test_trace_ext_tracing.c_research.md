# Research: sources/linux/tools/testing/selftests/bpf/progs/test_trace_ext_tracing.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_trace_ext_tracing.c` is a tracing-side companion for trace extension tests, exposing extension attachment points and observed return values. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `fentry` (`fentry/test_pkt_md_access_new`), `fexit` (`fexit/test_pkt_md_access_new`).
- types `sk_buff`.
- helpers/subprograms `BPF_PROG`.
- globals `fentry_called`, `fexit_called`, `_license`.

## Control Flow
The executable BPF entry points are `fentry` in `fentry/test_pkt_md_access_new`, `fexit` in `fexit/test_pkt_md_access_new`. Control is event-driven from tracing/probe attachment sections and primarily records arguments, cookies, return values, or counters for user-space assertions.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`; local selftest headers `vmlinux.h`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

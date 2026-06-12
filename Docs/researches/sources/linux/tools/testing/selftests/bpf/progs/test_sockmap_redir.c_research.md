# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_redir.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_redir.c` tests sockmap stream verdict redirection by selecting sockets from BPF maps and returning redirect/pass/drop verdicts. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- types `sk_msg_md`.
- globals `redirect_type`, `redirect_flags`, `_license`.
- macros/constants `redirect_map`, `redirect_hash`, `DEFINE_PROG`.

## Control Flow
No executable `SEC()` BPF entry point appears in this file; it is consumed as a header, static-link object, or verifier fixture rather than as a standalone attach target. Execution is driven by stream parser/verdict callbacks: parser programs return skb length or pass-through decisions, while verdict programs optionally clone, redirect, or pass traffic through map-selected sockets. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`; local selftest headers `bpf_misc.h`; BPF helpers or kfunc-style calls `bpf_map_lookup_elem`.

## Integration Points
global variables provide a skeleton-visible result channel for assertions.

## Risks
Sockmap verdict tests are sensitive to map type, socket state, and parser/verdict attachment order.

## Test and Build Signals
build signal is successful BPF object compilation or linking into a companion object; runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_progs_query.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_progs_query.c` provides minimal sockmap parser and verdict programs used by user space to query attached programs and verify section attachment accounting. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `prog_skb_verdict` (`sk_skb`), `prog_skmsg_verdict` (`sk_msg`).
- maps `sock_map` (BPF_MAP_TYPE_SOCKMAP).
- types `sk_msg_md`.
- globals `_license`.

## Control Flow
The executable BPF entry points are `prog_skb_verdict` in `sk_skb`, `prog_skmsg_verdict` in `sk_msg`. Execution is driven by stream parser/verdict callbacks: parser programs return skb length or pass-through decisions, while verdict programs optionally clone, redirect, or pass traffic through map-selected sockets.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`; local selftest headers `vmlinux.h`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Sockmap verdict tests are sensitive to map type, socket state, and parser/verdict attachment order.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

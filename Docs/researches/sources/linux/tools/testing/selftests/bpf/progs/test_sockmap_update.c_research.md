# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_update.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_update.c` tests BPF-side sockmap and sockhash updates and deletion paths from socket-oriented programs. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `copy_sock_map` (`tc`).
- maps `src` (BPF_MAP_TYPE_SOCKMAP), `dst_sock_map` (BPF_MAP_TYPE_SOCKMAP), `dst_sock_hash` (BPF_MAP_TYPE_SOCKHASH).
- types `bpf_sock`.
- globals `_license`.

## Control Flow
The executable BPF entry points are `copy_sock_map` in `tc`. Execution is driven by stream parser/verdict callbacks: parser programs return skb length or pass-through decisions, while verdict programs optionally clone, redirect, or pass traffic through map-selected sockets. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_sk_release`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Sockmap verdict tests are sensitive to map type, socket state, and parser/verdict attachment order.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

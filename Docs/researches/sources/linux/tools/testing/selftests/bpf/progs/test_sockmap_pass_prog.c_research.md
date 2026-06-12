# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_pass_prog.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_pass_prog.c` exercises sockmap stream parser/verdict pass-through paths, including skb verdict cloning and ingress redirection decisions for sockets stored in sockhash/sockmap-style maps. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `prog_skb_verdict` (`sk_skb/stream_verdict`), `prog_skb_verdict_clone` (`sk_skb/stream_verdict`), `prog_skb_parser` (`sk_skb/stream_parser`), `prog_skb_verdict_ingress` (`sk_skb/stream_verdict`), `prog_skb_verdict_ingress_strp` (`sk_skb/stream_parser`).
- maps `sock_map_rx` (BPF_MAP_TYPE_SOCKMAP), `sock_map_tx` (BPF_MAP_TYPE_SOCKMAP), `sock_map_msg` (BPF_MAP_TYPE_SOCKMAP).
- globals `clone_called`, `_license`.

## Control Flow
The executable BPF entry points are `prog_skb_verdict` in `sk_skb/stream_verdict`, `prog_skb_verdict_clone` in `sk_skb/stream_verdict`, `prog_skb_parser` in `sk_skb/stream_parser`, `prog_skb_verdict_ingress` in `sk_skb/stream_verdict`, `prog_skb_verdict_ingress_strp` in `sk_skb/stream_parser`. Execution is driven by stream parser/verdict callbacks: parser programs return skb length or pass-through decisions, while verdict programs optionally clone, redirect, or pass traffic through map-selected sockets. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`; BPF helpers or kfunc-style calls `bpf_sk_redirect_map`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Sockmap verdict tests are sensitive to map type, socket state, and parser/verdict attachment order.

## Test and Build Signals
build should emit executable BPF sections for 5 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

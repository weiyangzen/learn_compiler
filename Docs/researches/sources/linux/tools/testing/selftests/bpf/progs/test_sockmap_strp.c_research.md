# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_strp.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_strp.c` checks stream parser behavior for sockmap by parsing skb length and steering verdict handling through socket maps. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `prog_skb_verdict` (`sk_skb/stream_verdict`), `prog_skb_verdict_pass` (`sk_skb/stream_verdict`), `prog_skb_parser` (`sk_skb/stream_parser`), `prog_skb_parser_partial` (`sk_skb/stream_parser`).
- maps `sock_map` (BPF_MAP_TYPE_SOCKMAP).
- globals `verdict_max_size`, `_license`.

## Control Flow
The executable BPF entry points are `prog_skb_verdict` in `sk_skb/stream_verdict`, `prog_skb_verdict_pass` in `sk_skb/stream_verdict`, `prog_skb_parser` in `sk_skb/stream_parser`, `prog_skb_parser_partial` in `sk_skb/stream_parser`. Execution is driven by stream parser/verdict callbacks: parser programs return skb length or pass-through decisions, while verdict programs optionally clone, redirect, or pass traffic through map-selected sockets. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`; BPF helpers or kfunc-style calls `bpf_sk_redirect_map`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Sockmap verdict tests are sensitive to map type, socket state, and parser/verdict attachment order.

## Test and Build Signals
build should emit executable BPF sections for 4 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

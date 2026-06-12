# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tc_neigh_fib.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tc_neigh_fib.c` combines TC neighbor output with FIB lookup behavior for L2 rewrite and forwarding tests. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `tc_chk` (`tc`), `tc_dst` (`tc`), `tc_src` (`tc`).
- types `bpf_fib_lookup`, `in6_addr`, `bpf_redir_neigh`.
- helpers/subprograms `fill_fib_params_v4`, `fill_fib_params_v6`, `tc_redir`.
- globals `__license`.
- macros/constants `AF_INET`, `AF_INET6`.

## Control Flow
The executable BPF entry points are `tc_chk` in `tc`, `tc_dst` in `tc`, `tc_src` in `tc`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stdint.h`, `stdbool.h`, `stddef.h`, `linux/bpf.h`, `linux/stddef.h`, `linux/pkt_cls.h`, `linux/if_ether.h`, `linux/in.h`, `linux/ip.h`, `linux/ipv6.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`; BPF helpers or kfunc-style calls `bpf_fib_lookup`, `bpf_ntohs`, `bpf_redirect`, `bpf_redirect_neigh`, `bpf_skb_store_bytes`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 3 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

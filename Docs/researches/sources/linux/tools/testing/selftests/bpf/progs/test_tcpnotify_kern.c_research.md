# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tcpnotify_kern.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tcpnotify_kern.c` tests TCP BPF notification delivery by combining sockops callbacks with event reporting. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `bpf_testcb` (`sockops`).
- maps `global_map` (BPF_MAP_TYPE_ARRAY), `perf_event_map` (BPF_MAP_TYPE_PERF_EVENT_ARRAY).
- types `tcpnotify_globals`, `tcp_notifier`.
- globals `_license`.

## Control Flow
The executable BPF entry points are `bpf_testcb` in `sockops`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stddef.h`, `string.h`, `netinet/in.h`, `linux/bpf.h`, `linux/if_ether.h`, `linux/if_packet.h`, `linux/ip.h`, `linux/ipv6.h`, `linux/types.h`, `linux/socket.h`, `linux/tcp.h`, `bpf/bpf_helpers.h`, and 1 more; local selftest headers `test_tcpnotify.h`; BPF helpers or kfunc-style calls `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_ntohl`, `bpf_perf_event_output`, `bpf_sock_ops_cb_flags_set`, `bpf_testcb`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Tcp tests are sensitive to byte order, option length accounting, checksum handling, and callback op sequencing; tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

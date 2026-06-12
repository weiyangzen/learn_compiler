# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tcp_estats.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tcp_estats.c` collects TCP extended statistics through sockops and tracing hooks to verify kernel TCP state exposure to BPF. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `_dummy_tracepoint` (`tp/dummy/tracepoint`).
- maps `ev_record_map` (BPF_MAP_TYPE_HASH).
- types `sock_common`, `in6_addr`, `sock`, `inet_sock`, `pt_regs`, `tcp_estats_addrtype`, `tcp_estats_event_type`, `tcp_estats_event`, `tcp_estats_conn_id`, `tcp_estats_basic_event`, `dummy_tracepoint_args`.
- helpers/subprograms `tcp_estats_ev_init`, `unaligned_u32_set`, `conn_id_ipv4_init`, `conn_id_ipv6_init`, `tcp_estats_conn_id_init`, `tcp_estats_init`, `send_basic_event`.
- globals `_license`.
- macros/constants `_`, `TCP_ESTATS_MAGIC`, `sk_family`, `sk_v6_daddr`, `sk_v6_rcv_saddr`, `inet_daddr`, `inet_dport`.

## Control Flow
The executable BPF entry points are `_dummy_tracepoint` in `tp/dummy/tracepoint`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `string.h`, `linux/bpf.h`, `linux/ipv6.h`, `linux/version.h`, `sys/socket.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_get_prandom_u32`, `bpf_ktime_get_ns`, `bpf_map_update_elem`, `bpf_probe_read_kernel`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Tcp tests are sensitive to byte order, option length accounting, checksum handling, and callback op sequencing; tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

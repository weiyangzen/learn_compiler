# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tcpbpf_kern.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tcpbpf_kern.c` implements TCP BPF sockops selftest logic for connection callbacks, socket fields, and map-observed state. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `bpf_testcb` (`sockops`).
- types `tcpbpf_globals`, `bpf_sock`, `tcp_sock`.
- helpers/subprograms `get_tp_window_clamp`.
- globals `_license`.
- macros/constants `SOL_TCP`.

## Control Flow
The executable BPF entry points are `bpf_testcb` in `sockops`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`; local selftest headers `bpf_tracing_net.h`, `test_tcpbpf.h`; BPF helpers or kfunc-style calls `bpf_getsockopt`, `bpf_setsockopt`, `bpf_skc_to_tcp_sock`, `bpf_sock_ops_cb_flags_set`, `bpf_testcb`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above.

## Risks
Tcp tests are sensitive to byte order, option length accounting, checksum handling, and callback op sequencing; tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tcp_hdr_options.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tcp_hdr_options.c` tests TCP header option reservation, writing, parsing, and connection-state coordination through sockops callbacks. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `estab` (`sockops`).
- maps `hdr_stg_map` (BPF_MAP_TYPE_SK_STORAGE).
- types `bpf_test_option`, `hdr_stg`, `tcp_exprm_opt`, `tcp_opt`.
- helpers/subprograms `skops_want_cookie`, `skops_current_mss`, `option_total_len`, `write_test_option`, `store_option`, `parse_test_option`, `load_option`, `synack_opt_len`, `write_synack_opt`, `syn_opt_len`, `write_syn_opt`, `fin_opt_len`, `write_fin_opt`, `resend_in_ack`, `nodata_opt_len`, `write_nodata_opt`, and 10 more.
- globals `test_kind`, `test_magic`, `inherit_cb_flags`, `_license`.
- macros/constants `BPF_PROG_TEST_TCP_HDR_OPTIONS`.

## Control Flow
The executable BPF entry points are `estab` in `sockops`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stddef.h`, `errno.h`, `stdbool.h`, `sys/types.h`, `sys/socket.h`, `linux/tcp.h`, `linux/socket.h`, `linux/bpf.h`, `linux/types.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`; local selftest headers `test_tcp_hdr_options.h`, `bpf_misc.h`; BPF helpers or kfunc-style calls `bpf_load_hdr_opt`, `bpf_reserve_hdr_opt`, `bpf_setsockopt`, `bpf_sk_storage_get`, `bpf_store_hdr_opt`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Tcp tests are sensitive to byte order, option length accounting, checksum handling, and callback op sequencing; tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tcp_custom_syncookie.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tcp_custom_syncookie.c` implements a custom TCP SYN cookie parser/generator selftest covering TCP option parsing, checksums, MSS tables, timestamps, and syncookie kfunc integration. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `tcp_custom_syncookie` (`tc`).
- types `tcp_syncookie`, `bpf_tcp_req_attrs`, `bpf_sock_tuple`, `bpf_sock`, `sock`.
- helpers/subprograms `tcp_load_headers`, `tcp_reload_headers`, `tcp_validate_header`, `tcp_parse_option`, `tcp_parse_options`, `tcp_validate_sysctl`, `tcp_prepare_cookie`, `tcp_write_options`, `tcp_handle_syn`, `tcp_validate_cookie`, `tcp_handle_ack`.
- globals `msstab4`, `msstab6`, `_license`.
- macros/constants `MAX_PACKET_OFF`, `COOKIE_BITS`, `COOKIE_MASK`, `MSS_LOCAL_IPV4`, `MSS_LOCAL_IPV6`.

## Control Flow
The executable BPF entry points are `tcp_custom_syncookie` in `tc`. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`; local selftest headers `vmlinux.h`, `bpf_tracing_net.h`, `bpf_kfuncs.h`, `test_siphash.h`, `test_tcp_custom_syncookie.h`, `bpf_misc.h`; BPF helpers or kfunc-style calls `bpf_csum_diff`, `bpf_get_prandom_u32`, `bpf_htonl`, `bpf_htons`, `bpf_loop`, `bpf_ntohl`, `bpf_ntohs`, `bpf_redirect`, `bpf_sk_assign_tcp_reqsk`, `bpf_sk_release`, `bpf_skb_change_tail`, `bpf_skc_lookup_tcp`, `bpf_skc_to_tcp_sock`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Packet data pointers must be reloaded after helpers that can move skb/xdp data; tcp tests are sensitive to byte order, option length accounting, checksum handling, and callback op sequencing; tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.

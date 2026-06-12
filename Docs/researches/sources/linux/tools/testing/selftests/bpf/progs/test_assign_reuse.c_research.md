# Research: sources/linux/tools/testing/selftests/bpf/progs/test_assign_reuse.c

## Purpose

This reuseport/TC selftest exercises `bpf_sk_assign` after socket selection. It parses TCP/UDP packets, consults a reuseport-selected socket cookie, and verifies assignment/release behavior.

## Important APIs/Data Structures

- Functions/program labels: `reuse_accept`, `reuse_drop`, `assign_sk`, `maybe_assign_tcp`, `maybe_assign_udp`, `tc_main`.
- BPF helpers/kfunc calls: `bpf_get_socket_cookie`, `bpf_map_lookup_elem`, `bpf_sk_assign`, `bpf_sk_release`, `bpf_htons`.
- Map definitions: `sk_map (BPF_MAP_TYPE_SOCKMAP)`.
- Important structs/types referenced or declared include `tcphdr`, `udphdr`, `sk_reuseport_md`, `__sk_buff`, `bpf_sock`, `ethhdr`, `iphdr`, `ipv6hdr`.
- Global state used as selftest signals includes `dest_port`.

## Control Flow

- Reuseport programs capture selected socket identity, while the TC classifier parses packet headers and attempts `bpf_sk_assign` for TCP or UDP based on tuple and cookie checks.

## Dependencies

- Direct includes: `stdbool.h`, `linux/bpf.h`, `linux/if_ether.h`, `linux/in.h`, `linux/ip.h`, `linux/ipv6.h`, `linux/tcp.h`, `linux/udp.h`, `bpf/bpf_endian.h`, `bpf/bpf_helpers.h`, `linux/pkt_cls.h`.
- Runtime helper/kfunc dependencies: `bpf_get_socket_cookie`, `bpf_map_lookup_elem`, `bpf_sk_assign`, `bpf_sk_release`, `bpf_htons`.
- Depends on networking context types and packet/socket helper availability for the declared program type.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `.maps`, `sk_reuseport`, `tc`.
- User-space tests can configure or inspect map state through `sk_map (BPF_MAP_TYPE_SOCKMAP)`.

## Risks

- Packet pointer invalidation after helpers such as pull/adjust operations requires revalidation before later packet access.
- Socket/conntrack references must be released on every path that acquires them.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: packet verdicts, socket/storage map state, helper return codes, and reference cleanup determine test success.

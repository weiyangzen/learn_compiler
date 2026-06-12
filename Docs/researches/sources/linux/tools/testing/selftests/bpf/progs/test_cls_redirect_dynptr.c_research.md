# Research: sources/linux/tools/testing/selftests/bpf/progs/test_cls_redirect_dynptr.c

## Purpose

This classifier redirect selftest implements packet parsing, socket lookup, MTU checks, checksum updates, encapsulation, and redirect decisions for the cls_redirect test family.

## Important APIs/Data Structures

- Functions/program labels: `ipv4_is_fragment`, `pkt_parse_ipv4`, `pkt_parse_icmp_l4_ports`, `pkt_checksum_fold`, `pkt_ipv4_checksum`, `pkt_skip_ipv6_extension_headers`, `pkt_parse_ipv6`, `accept_locally`, `forward_with_gre`, `forward_to_next_hop`, `skip_next_hops`, `get_next_hop`, `fill_tuple`, `classify_tcp`, `classify_udp`, `classify_icmp`, `process_icmpv4`, `process_icmpv6` and others.
- BPF helpers/kfunc calls: `bpf_htons`, `bpf_dynptr_read`, `bpf_map_lookup_elem`, `bpf_skb_adjust_room`, `bpf_csum_level`, `bpf_redirect`, `bpf_skb_load_bytes`, `bpf_skb_store_bytes`, `bpf_l3_csum_replace`, `bpf_check_mtu`, `bpf_skb_pull_data`, `bpf_dynptr_slice_rdwr`, `bpf_ntohs`, `bpf_dynptr_write`, `bpf_skc_lookup_tcp`, `bpf_sk_release`, `bpf_tcp_check_syncookie`, `bpf_sk_lookup_udp` and others.
- Map definitions: `metrics_map (BPF_MAP_TYPE_PERCPU_ARRAY)`.
- Important structs/types referenced or declared include `bpf_sock_tuple`, `iphdr_info`, `iphdr`, `bpf_dynptr`, `ipv6hdr`, `__sk_buff`, `in_addr`, `ethhdr`, `gre_base_hdr`, `tcphdr`, `bpf_sock`, `icmphdr`, `icmp6hdr`, `udphdr`.
- Compile-time configuration/macros visible in the file include `offsetofend`, `IP_OFFSET_MASK=(0x1FFF)`, `IP_MF=(0x2000)`, `MAYBE_RETURN`.
- Global state used as selftest signals includes `ENCAPSULATION_PORT`, `ENCAPSULATION_IP`, `CONTINUE_PROCESSING`, `payload_off`, `off`.

## Control Flow

- The TC classifier parses Ethernet/IP/L4 headers, classifies TCP/UDP/ICMP traffic, optionally looks up sockets, rewrites encapsulation/checksum state, checks MTU, and returns local accept, drop, or redirect actions.

## Dependencies

- Direct includes: `stdbool.h`, `stddef.h`, `stdint.h`, `string.h`, `linux/bpf.h`, `linux/icmp.h`, `linux/icmpv6.h`, `linux/if_ether.h`, `linux/in.h`, `linux/ip.h`, `linux/ipv6.h`, `linux/pkt_cls.h`, `linux/tcp.h`, `netinet/udp.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`, `test_cls_redirect.h`, `bpf_kfuncs.h`.
- Runtime helper/kfunc dependencies: `bpf_htons`, `bpf_dynptr_read`, `bpf_map_lookup_elem`, `bpf_skb_adjust_room`, `bpf_csum_level`, `bpf_redirect`, `bpf_skb_load_bytes`, `bpf_skb_store_bytes`, `bpf_l3_csum_replace`, `bpf_check_mtu`, `bpf_skb_pull_data`, `bpf_dynptr_slice_rdwr`, `bpf_ntohs`, `bpf_dynptr_write`, `bpf_skc_lookup_tcp`, `bpf_sk_release`, `bpf_tcp_check_syncookie`, `bpf_sk_lookup_udp` and others.
- Depends on networking context types and packet/socket helper availability for the declared program type.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `.maps`, `tc`.
- User-space tests can configure or inspect map state through `metrics_map (BPF_MAP_TYPE_PERCPU_ARRAY)`.
- Integrates with the cls_redirect packet tests and, where present, shared header/subprogram files in this same listed file set.

## Risks

- Packet pointer invalidation after helpers such as pull/adjust operations requires revalidation before later packet access.
- Socket/conntrack references must be released on every path that acquires them.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: packet verdicts, socket/storage map state, helper return codes, and reference cleanup determine test success.

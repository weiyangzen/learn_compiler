# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_flow.c

## Purpose
Implements a focused BPF selftest object with sections `flow_dissector, .maps, .maps, flow_dissector, license`. The program is compiled into the selftests/progs corpus and loaded by a matching user-space test or generic test loader.

## Important APIs/Data Structures
Sections: `flow_dissector`, `.maps`, `license`. Maps/data: `jmp_table` (BPF_MAP_TYPE_PROG_ARRAY, key sizeof(__u32, value sizeof(__u32); `last_dissection` (BPF_MAP_TYPE_HASH, key __u32, value struct bpf_flow_keys). Functions/callbacks: `export_flow_keys`, `ip6_flowlabel`, `bpf_flow_dissect_get_header`, `parse_eth_proto`, `_dissect`, `parse_ip_proto`, `parse_ipv6_proto`, `PROG`; BPF_PROG-style wrappers: 0. Globals and knobs: `__license`. Kernel/user visible structs or local type references: `vlan_hdr`, `gre_hdr`, `frag_hdr`, `bpf_flow_keys`, `ipv6hdr`, `__sk_buff`, `iphdr`, `icmphdr`, `ethhdr`, `tcphdr`, `udphdr`, `ipv6_opt_hdr`. Helper/kfunc calls observed: `bpf_flow_dissect_get_header`, `bpf_htonl`, `bpf_htons`, `bpf_map_update_elem`, `bpf_skb_load_bytes`, `bpf_tail_call_static`.

## Control Flow
Execution enters through the declared BPF sections and flows through `export_flow_keys`, `ip6_flowlabel`, `bpf_flow_dissect_get_header`, `parse_eth_proto`, `_dissect`, `parse_ip_proto`, `parse_ipv6_proto`, `PROG`. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `limits.h`, `stddef.h`, `stdbool.h`, `string.h`, `linux/pkt_cls.h`, `linux/bpf.h`, `linux/in.h`, `linux/if_ether.h`, `linux/icmp.h`, `linux/ip.h`, `linux/ipv6.h`, `linux/tcp.h`; plus 7 more. Defined macros: `PROG`, `PROG_`, `FLOW_CONTINUE_SADDR`, `IP`, `IPV6`, `IPV6OP`, `IPV6FR`, `MPLS`, `VLAN`, `MAX_PROG`, `IP_MF`, `IP_OFFSET`; plus 3 more. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Integrated through the selftests BPF build, libbpf skeleton generation, and either generic test_loader annotations or a dedicated user-space test that loads the object.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations

## Test/Build Signals
successful clang/libbpf build must preserve section names `flow_dissector`, `.maps`, `license`; BPF object compilation plus the matching selftest subcase is the practical signal.

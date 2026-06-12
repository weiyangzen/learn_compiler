# Research: sources/linux/samples/bpf/parse_varlen.c

## Purpose
Demonstrates variable-length packet parsing with direct packet access across VLAN, IPv4, IPv6, and simple tunneling cases.

## Important APIs/Data Structures
Defines helpers `tcp`, `udp`, `parse_ipv4`, `parse_ipv6`, and entry `handle_ingress` in section `varlen`, plus constants for pktgen UDP port and debug printing.

## Control Flow
`handle_ingress` parses Ethernet and up to two VLAN headers, then dispatches to IPv4 or IPv6 parsing. IPv4/IPv6 helpers handle IPIP and IPv6-in-IPv6 cases, compute transport offsets, and call TCP/UDP helpers. TCP port 80 or UDP port 9 traffic returns `TC_ACT_SHOT`.

## Dependencies
Depends on verifier-friendly bounds checks, Linux VLAN/IP/TCP/UDP headers, `ip_is_fragment`, `htons`, and optional `bpf_trace_printk`.

## Integration Points
Built as a parser sample BPF object and compares against simpler parser variants.

## Risks
Protocol fields are sometimes compared before byte-order conversion depending on header source, so correctness is sensitive to expected endianness. Only a limited set of extension/tunnel cases is handled.

## Test/Build Signals
Successful verifier load is key because variable offsets stress bounds reasoning. Runtime tests should cover VLAN, IPv4, IPv6, IPIP, TCP/80, and UDP/9.

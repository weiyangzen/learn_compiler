# Research: sources/linux/samples/bpf/parse_simple.c

## Purpose
Demonstrates direct packet access for a simple fixed-layout IPv4 UDP parser that drops pktgen port 9 traffic.

## Important APIs/Data Structures
Defines local unpacked `struct eth_hdr`, entry `handle_ingress` in section `simple`, and uses kernel `iphdr`/`udphdr`.

## Control Flow
The program obtains `data` and `data_end`, performs one bounds check for Ethernet, IPv4, and UDP headers, validates IPv4/UDP/non-fragment conditions, and returns `TC_ACT_SHOT` for UDP destination port 9.

## Dependencies
Depends on direct packet access verifier rules, Linux networking headers, `ip_is_fragment`, and htons conversion.

## Integration Points
Built with parser examples and useful as a contrast to `parse_ldabs.c` and `parse_varlen.c`.

## Risks
Only handles non-fragmented IPv4 with `ihl == 5`; VLAN, IPv6, options, and encapsulation are intentionally ignored.

## Test/Build Signals
Verifier acceptance of the single bounds check is the important build signal. Runtime should drop only the fixed-layout UDP port 9 packets.

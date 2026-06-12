# Research: sources/linux/samples/bpf/parse_ldabs.c

## Purpose
Shows packet parsing using legacy absolute load helpers to drop IPv4 UDP packets destined to pktgen port 9.

## Important APIs/Data Structures
Defines `DEFAULT_PKTGEN_UDP_PORT`, fragment masks, helper `ip_is_fragment`, and BPF entry `handle_ingress` in section `ldabs`.

## Control Flow
The program checks Ethernet protocol, IPv4 UDP protocol and header length byte, skips fragments, then reads UDP destination port and returns `TC_ACT_SHOT` for port 9, otherwise returns zero.

## Dependencies
Depends on `bpf_legacy.h` load helpers, Linux IP/UDP/ethernet headers, and TC-style return codes.

## Integration Points
Built as one of the parser comparison BPF objects by `samples/bpf/Makefile`.

## Risks
The parser assumes fixed IPv4 header length `0x45` and Ethernet layout. Absolute loads are legacy style and less flexible than direct packet access.

## Test/Build Signals
Build success as `parse_ldabs.o` and packet tests showing UDP port 9 packets dropped while others pass.

# Research: sources/linux/samples/bpf/sockex2_kern.c

## Purpose
Socket-filter BPF program that parses packet flow keys and aggregates packets/bytes by destination address.

## Important APIs/Data Structures
Defines `struct vlan_hdr`, `struct flow_key_record`, helper parsers for IPv4, IPv6, GRE, IPIP, VLAN, and transport offsets, `struct pair`, hash map `hash_map`, and entry `bpf_prog2`.

## Control Flow
`bpf_prog2` calls `flow_dissector`. The dissector starts at Ethernet, handles VLANs, parses IPv4/IPv6 addresses, handles limited encapsulation, reads transport ports where applicable, and returns a destination key. The entry then updates or inserts packet/byte counters.

## Dependencies
Depends on legacy packet load helpers, Linux tunnel/IP headers, BPF hash maps, and socket filter context.

## Integration Points
Loaded by `sockex2_user.c`, which prints map entries as destination IP counters.

## Risks
Parsing uses legacy absolute loads without explicit data bounds checks, relying on helper semantics. IPv6 addresses are reduced to a 32-bit XOR hash, so collisions are possible. Complex encapsulations are not fully handled.

## Test/Build Signals
Build to `sockex2_kern.o` and successful map updates when loopback traffic is generated.

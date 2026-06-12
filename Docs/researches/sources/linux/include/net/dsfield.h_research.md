# Research: sources/linux/include/net/dsfield.h

## Purpose
`dsfield.h` provides inline helpers to read and modify the IPv4/IPv6 Differentiated Services field.

## Important APIs/data structures
Important helpers are `ipv4_get_dsfield`, `ipv6_get_dsfield`, `ipv4_change_dsfield`, and `ipv6_change_dsfield`.

## Control flow
Read helpers extract the DS field from IPv4 TOS or the IPv6 version/traffic-class/flow-label word. Change helpers apply `(old & mask) | value`; IPv4 also updates the header checksum incrementally, while IPv6 rewrites the traffic-class bits in the first 16 bits of the header.

## Dependencies
It depends on IPv4/IPv6 header structures, byte-order helpers, and checksum types.

## Integration points
It is used by QoS, ECN, TC, tunnel, and CoDel CE-threshold code that reads or changes packet traffic class bits.

## Risks
IPv4 checksum adjustment must remain correct under one's-complement arithmetic. IPv6 bit masking must preserve version and flow-label bits. Callers must pass masks/values already positioned for the DS field.

## Test/build signals
Build coverage comes from packet marking/classification users. Runtime tests should verify IPv4 checksum remains valid after DS-field changes and IPv6 traffic class changes preserve flow label and version.

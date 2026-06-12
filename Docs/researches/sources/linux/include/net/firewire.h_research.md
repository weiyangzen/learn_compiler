# Research: sources/linux/include/net/firewire.h

## Purpose
`firewire.h` defines pseudo link-layer address and header layouts for IP over IEEE 1394 FireWire networking.

## Important APIs/data structures
It defines `FWNET_ALEN`, `union fwnet_hwaddr`, `FWNET_HLEN`, and `struct fwnet_header`. The hardware address embeds EUI-64 unique ID, max packet size, speed, and FIFO address fields.

## Control flow
FireWire networking code uses the pseudo hardware address to identify peers and builds/parses `fwnet_header` with a 16-byte destination address and protocol field before payload.

## Dependencies
It depends only on Linux fixed-width and big-endian types.

## Integration points
It integrates FireWire network devices with generic Ethernet-like protocol demultiplexing while preserving RFC-defined FireWire address metadata.

## Risks
The packed layouts must match the FireWire networking ABI. Incorrect endianness or address length handling would break neighbor identity or protocol demultiplexing.

## Test/build signals
Build coverage comes from FireWire net driver users. Runtime validation should cover header length, address serialization, peer discovery, and IPv4/IPv6 packet exchange over FireWire.

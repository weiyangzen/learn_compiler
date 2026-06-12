# Research: sources/linux/include/uapi/linux/rpl.h

## Purpose
`rpl.h` defines the IPv6 Routing Protocol for Low-Power and Lossy Networks source routing header format for Linux UAPI consumers. It lets packet parsers and tunnel code identify and manipulate RPL-specific IPv6 extension header fields.

## Important APIs/Data Structures
The core exported structure is `struct ipv6_rpl_sr_hdr`, which includes next-header, header-length, routing-type, segments-left, compression fields, padding/reserved fields, and an inline address vector. Macros define RPL routing type and field masks/shifts for compressed prefix/address lengths and padding semantics.

## Control Flow
There is no executable control flow. Packet construction fills the header fields and appends compressed IPv6 addresses; packet parsing reads `segments_left`, decompression metadata, and the address vector to recover the source route.

## Dependencies
The header depends on fixed-width Linux integer types and IPv6 extension header conventions. It is usually consumed together with IPv6 routing and tunnel headers.

## Integration Points
Integration is with IPv6 RPL tunnel handling, low-power network stacks, packet analyzers, and any userspace utility that needs to encode or inspect RPL source routing headers.

## Risks
Compressed address lengths, padding, and variable header length are easy to misinterpret. Incorrect bounds checks can make parsers walk past the end of a packet, while wrong compression assumptions can create invalid routes or interoperability failures with RPL peers.

## Test/Build Signals
Signals include UAPI compilation, packet encode/decode tests for compressed and uncompressed addresses, malformed-length rejection, and interoperability captures showing Linux-generated RPL headers match expected wire format.


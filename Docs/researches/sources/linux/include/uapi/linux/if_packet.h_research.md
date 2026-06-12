# Research: sources/linux/include/uapi/linux/if_packet.h

## Purpose
Describes AF_PACKET sockets, packet mmap rings, membership requests, fanout settings, auxdata, and TPACKET v1/v2/v3 shared memory layouts.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI__LINUX_IF_PACKET_H`, 70 object-like macros, 1 function-like macros, 20 named struct/union declarations, 1 enum declarations. Named structures/unions: `sockaddr_pkt`, `sockaddr_ll`, `tpacket_stats`, `tpacket_stats_v3`, `tpacket_rollover_stats`, `tpacket_stats_u`, `tpacket_auxdata`, `tpacket_hdr`, `tpacket2_hdr`, `tpacket_hdr_variant1`, `tpacket3_hdr`, `tpacket_bd_ts`, `tpacket_hdr_v1`, `tpacket_bd_header_u`, `tpacket_block_desc`, `tpacket_req`, `tpacket_req3`, `tpacket_req_u`, plus 2 more. Enum namespaces: `tpacket_versions`. Function-like helper macros: `TPACKET_ALIGN(x)`. Dominant constant families: `TP` (18), `PACKET_FANOUT` (14), `PACKET_MR` (4), `PACKET_TX` (3), `PACKET_VNET` (2), `PACKET_HOST` (1), `PACKET_BROADCAST` (1), `PACKET_MULTICAST` (1).

Representative constants and aliases:
- `PACKET_HOST` = `0`
- `PACKET_BROADCAST` = `1`
- `PACKET_MULTICAST` = `2`
- `PACKET_OTHERHOST` = `3`
- `PACKET_OUTGOING` = `4`
- `PACKET_VERSION` = `10`
- `PACKET_FANOUT_ROLLOVER` = `3`
- `TP_STATUS_CSUM_VALID` = `(1 << 7)`
- `TPACKET3_HDRLEN` = `(TPACKET_ALIGN(sizeof(struct tpacket3_hdr)) + sizeof(struct sockaddr_ll))`
- `PACKET_MR_MULTICAST` = `0`
- `PACKET_MR_PROMISC` = `1`
- `PACKET_MR_ALLMULTI` = `2`
- `PACKET_MR_UNICAST` = `3`
- `PACKET_LOOPBACK` = `5`

## Control Flow
Applications create packet sockets, set PACKET_* options, optionally mmap RX/TX rings with tpacket_req variants, and exchange ownership through tpacket status bits.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<asm/byteorder.h>`, `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
Packet capture/transmit tools, libpcap, traffic generators, BPF fanout users, and net/core packet socket implementation share these structures.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Ring layout alignment, timestamp interpretation, endianness of protocol fields, and TPACKET version mismatches can silently corrupt capture data.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
Build checks, packet socket selftests, libpcap interoperability, mmap ring smoke tests, and fanout option tests are important signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.

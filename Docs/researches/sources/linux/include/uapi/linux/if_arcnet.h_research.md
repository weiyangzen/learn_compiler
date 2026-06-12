# Research: sources/linux/include/uapi/linux/if_arcnet.h

## Purpose
This header defines ARCnet link-layer packet constants and header layouts. It covers ARCnet protocol IDs, address length, RFC1201/RFC1051 encapsulations, Ethernet encapsulation, capability records, hardware header, and composite packet header.

## Important APIs and Data Structures
`ARC_P_*` constants identify IP, IPv6, ARP, RARP, IPX, Ethernet encapsulation, and legacy protocols. `ARCNET_ALEN` defines one-byte node addresses. Structs include `arc_rfc1201`, `arc_rfc1051`, `arc_eth_encap`, `arc_cap`, `arc_hardware`, and `archdr`.

## Control Flow
Packet parsing starts with `arc_hardware`, then interprets the protocol-specific union in `archdr` according to the protocol ID. Encapsulation-specific header sizes guide where payload begins.

## Dependencies
It includes `<linux/types.h>` and `<linux/if_ether.h>`.

## Integration Points
It integrates with ARCnet network drivers and packet tools that decode or construct ARCnet frames.

## Risks
ARCnet uses one-byte hardware addresses and multiple historical encapsulations. Parsers must branch on protocol ID and not assume Ethernet address or header sizes.

## Test and Build Signals
Build signals include ARCnet driver/tool compilation. Runtime signals include correct frame classification, IP/ARP payload delivery, and header-size handling for RFC1201, RFC1051, and Ethernet-encapsulated frames.

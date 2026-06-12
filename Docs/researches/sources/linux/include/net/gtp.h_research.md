# Research: sources/linux/include/net/gtp.h

## Purpose
Defines GPRS Tunneling Protocol constants, packet header layouts, extension header layout, PDU session info, and device identification.

## Important APIs/Data Structures
Constants cover GTP0 and GTP1-U ports, echo and T-PDU message types, and extension flags. `gtp0_header`, `gtp1_header`, and `gtp1_header_long` model protocol headers. `gtp_ie`, `gtp0_packet`, and `gtp1u_packet` describe recovery IE-containing packets. `gtp_pdu_session_info` carries 5G PDU type and QFI.

## Control Flow
There is no executable flow beyond `netif_is_gtp()`, which checks a device's rtnl link kind. Protocol code elsewhere parses header variants according to version, flags, and extension header presence.

## Dependencies
Depends on netdevice, basic types, and rtnetlink device metadata.

## Integration Points
Used by GTP tunnel devices, mobile core/user-plane packet handling, rtnetlink device type checks, and extension-header parsing.

## Risks
Packed wire structs must be accessed with alignment and endian awareness. GTP1 optional sequence/NPDU/extension fields are indicated by flag bits; using the short header when flags require the long header would misparse payload offsets.

## Test/Build Signals
Signals include GTP device detection, GTP0/GTP1-U packet parsing, echo handling, T-PDU forwarding, extension header handling, and QFI/PDU session extraction.

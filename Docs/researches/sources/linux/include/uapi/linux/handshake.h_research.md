# Research: sources/linux/include/uapi/linux/handshake.h

## Purpose
This header defines the Generic Netlink ABI for kernel-to-user handshake services. It provides the family name/version, handler classes, message types, authentication modes, attributes, and multicast group names used for delegated handshake negotiation such as TLS daemon assistance.

## Important APIs and Data Structures
`HANDSHAKE_FAMILY_NAME` and `HANDSHAKE_FAMILY_VERSION` identify the family. Enums define handler classes, message types, authentication values, accept/done attributes, request attributes, and notification attributes. `HANDSHAKE_MCGRP_NONE` and `HANDSHAKE_MCGRP_TLSHD` name multicast groups.

## Control Flow
Kernel code publishes or requests a handshake, user-space listeners receive notifications or netlink requests, an agent accepts work, performs the handshake-specific protocol, and reports completion with the defined attributes.

## Dependencies
The header is self-contained; it is intended to be used with Generic Netlink infrastructure supplied by other headers.

## Integration Points
It integrates with kernel consumers that offload handshakes and with user-space daemons subscribed to the handshake multicast groups. The class and auth enums classify the handshake service.

## Risks
Attribute parsing must be forward-compatible because this is an extensible netlink family. User-space agents must validate handler class and authentication mode before accepting work, or requests could be mishandled.

## Test and Build Signals
Build signals include netlink daemon and kernel family compilation. Runtime signals include successful family discovery, multicast subscription, accept/done request cycles, and correct handling of TLS handshake notifications.

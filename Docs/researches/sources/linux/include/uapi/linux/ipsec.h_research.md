# Research: sources/linux/include/uapi/linux/ipsec.h

## Purpose
`ipsec.h` defines small UAPI constants and enums shared by Linux IPsec policy/state handling. It names wildcard values, direction/type/mode/level categories, request-ID limits, and replay window defaults.

## Important APIs/Data Structures
The header is enum/macro based. Constants include `IPSEC_PORT_ANY`, `IPSEC_ULPROTO_ANY`, `IPSEC_PROTO_ANY`, `IPSEC_MANUAL_REQID_MAX`, and `IPSEC_REPLAYWSIZE`. Enums cover policy direction, policy type, mode, and policy level values used by IPsec configuration paths.

## Control Flow
User space describes IPsec policies or states through higher-level interfaces and uses these values to specify wildcard matching, inbound/outbound/forward direction, transport/tunnel/BEET modes, and policy requirements. Kernel IPsec code interprets them when matching packets and selecting transforms.

## Dependencies
The header includes `<linux/pfkeyv2.h>`, linking these definitions to the PF_KEY/IPsec UAPI family.

## Integration Points
It integrates with XFRM and PF_KEY consumers, IPsec keying daemons, policy management tools, and IPv4/IPv6 security header handling.

## Risks
Mode and level values have policy semantics not visible in this header; using the wrong value can silently change enforcement from optional to required or change tunnel behavior. Wildcard protocol and port constants must be distinguished from valid protocol values in matching code.

## Test/Build Signals
Build checks should compile alongside PF_KEY and XFRM headers. Runtime tests should install policies for each direction and mode, verify wildcard matching, and confirm request IDs stay within `IPSEC_MANUAL_REQID_MAX`.

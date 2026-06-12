# Research: sources/linux/include/net/tun_proto.h

## Purpose
This header maps lightweight TUN protocol identifiers to Ethernet protocol numbers and back. It supports protocol tagging for TUN-like devices without requiring a full Ethernet header.

## Important APIs/Data Structures
- `TUN_P_IPV4`, `TUN_P_IPV6`, `TUN_P_ETHERNET`, `TUN_P_NSH`, and `TUN_P_MPLS_UC` are compact protocol IDs.
- `tun_p_to_eth_p()` converts a TUN protocol ID to `ETH_P_*`.
- `tun_p_from_eth_p()` converts an Ethernet protocol number back to a TUN protocol ID.

## Control Flow
Both helpers use switch statements. Known protocols map directly between compact IDs and big-endian Ethernet protocol constants. Unknown values map to zero in either direction, signaling unsupported or absent protocol classification.

## Dependencies
The header depends on Linux Ethernet protocol constants from `if_ether.h`, MPLS constants from `mpls.h`, and endian-safe `__be16` protocol representation.

## Integration Points
TUN/TAP, lightweight tunnel, or virtual-device paths can use these helpers when converting between userspace-visible TUN protocol metadata and skb Ethernet protocol fields.

## Risks
Returning zero for unknown protocols is simple but requires callers to reject or handle zero explicitly. Adding protocols requires symmetric updates to both conversion helpers. Protocol IDs are compact local ABI and should remain stable for users that store them.

## Test/Build Signals
Build signal is inclusion by TUN or virtual networking code. Unit-style tests should verify all defined round trips and unknown-value zero behavior.

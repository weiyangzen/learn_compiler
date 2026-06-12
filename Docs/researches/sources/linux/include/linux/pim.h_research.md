# Research: sources/linux/include/linux/pim.h

## Purpose
`pim.h` defines kernel protocol structures and helpers for Protocol Independent Multicast (PIM), covering PIMv1/v2 message types, headers, register flags, and basic parsing helpers.

## Important APIs/Data Structures
- `PIM_V1_VERSION`, `PIM_V1_REGISTER`, `PIM_VERSION`, and `PIM_NULL_REGISTER` define protocol constants.
- The anonymous enum defines PIMv2 message types from Hello through Candidate-RP-Advertisement.
- `struct pimhdr` models the common PIM header with packed type/version byte, reserved byte, and checksum.
- `struct pimreghdr` extends the common fields with register flags.
- `pim_rcv_v1()` declares PIMv1 receive handling.
- Inline helpers include `ipmr_pimsm_enabled()`, `pim_hdr()`, `pim_hdr_version()`, `pim_hdr_type()`, and `pim_ipv4_all_pim_routers()`.

## Control Flow
Network receive code can locate the PIM header from an skb transport header, split the version and message type out of the type byte, check multicast-router destination addresses, and dispatch to version-specific handlers such as `pim_rcv_v1()`.

## Dependencies
The header depends on `linux/skbuff.h` for `struct sk_buff` and skb transport access, plus `asm/byteorder.h` for endian conversion.

## Integration Points
It integrates IPv4 multicast routing, PIM sparse/dense mode support, skb parsing, and protocol receive paths.

## Risks
Header helpers assume the skb transport header is set and contains enough data; callers must validate packet length before dereferencing. Endianness constants must remain network-order. `ipmr_pimsm_enabled()` only reports built-in PIM-SM support, not runtime configuration.

## Test/Build Signals
Build signals include multicast routing with `CONFIG_IP_PIMSM_V1` and `CONFIG_IP_PIMSM_V2`. Runtime signals include correct parsing of PIM versions/types, PIM Register handling, and recognition of 224.0.0.13 all-PIM-routers traffic.

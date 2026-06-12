# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpkg.h

## Purpose
`dpkg.h` defines the Data Path Key Generator profile model used by DPAA2 objects when configuring hashing, QoS, and flow steering keys. It is a declarative header: callers describe packet-field extractions and optional byte masks, and lower-level command code serializes that profile for firmware.

## Important APIs and Data Structures
- `DPKG_NUM_OF_MASKS` limits masks per extraction to four; `DPKG_MAX_NUM_OF_EXTRACTS` limits a key profile to ten extractions.
- `enum dpkg_extract_from_hdr_type` selects offset-from-header, offset-from-field, or full-field extraction.
- `enum dpkg_extract_type` selects extraction from parsed headers, raw data, or parser result bytes.
- `struct dpkg_mask` describes one byte mask and its offset in an extracted byte range.
- `enum net_prot` enumerates protocols the parser/key generator can target, including Ethernet, VLAN, IPv4/IPv6/IP, TCP/UDP/SCTP, tunnel/PPP/MPLS/IPsec/MACsec/GTP/user-defined protocols, and payload.
- `NH_FLD_*` bit definitions enumerate extractable fields for each supported protocol.
- `struct dpkg_extract` combines extraction type, protocol/field/offset/size/hdr-index data, and optional masks.
- `struct dpkg_profile_cfg` is the full profile consumed by DPNI key configuration preparation.

## Control Flow
- There is no executable control flow in this header.
- Runtime flow is external: DPNI code receives a `dpkg_profile_cfg`, validates/encodes each `dpkg_extract`, copies masks, and passes the encoded key profile to MC commands for RX hash, flow steering, or QoS table configuration.

## Dependencies
- Depends only on `linux/types.h` and kernel `BIT()` style bit macros made available through included kernel type headers.
- Used by `dpni.h` and `dpni.c` in this subset, especially `dpni_prepare_key_cfg()` and distribution/table configuration structures.

## Integration Points
- `dpni_prepare_key_cfg()` serializes `struct dpkg_profile_cfg` into the opaque key buffer expected by firmware.
- DPNI distribution APIs (`dpni_set_rx_tc_dist`, `dpni_set_rx_fs_dist`, `dpni_set_rx_hash_dist`, QoS/FS entry APIs) consume key profiles or buffers derived from these definitions.
- TC or ethtool RSS/flow-steering code elsewhere can map Linux match fields to `NET_PROT_*` plus `NH_FLD_*` selectors.

## Risks
- The protocol and field enumerations are firmware ABI inputs; renumbering enum values or changing bit definitions would break key generation compatibility.
- The `NET_PROT_IPv4` and `NET_PROT_IPv6` names mentioned in comments do not match the actual enum names `NET_PROT_IPV4` and `NET_PROT_IPV6`, a documentation-only mismatch that can mislead users.
- The typo `NH_FLD_SCTP_CHUNK_DATA_BEGGINING` is ABI-visible as a macro name; fixing it mechanically could break source compatibility.
- Profiles exceeding extraction or mask limits must be rejected by encoder code; this header alone does not enforce runtime bounds.

## Test/Build Signals
- Header compile tests should include `dpni.h` and build `dpni_prepare_key_cfg()` users with representative profiles for header, data, parser-result, and masked extractions.
- Runtime tests should configure RSS/hash and flow steering for common fields such as L2 destination, VLAN TCI, IPv4/IPv6 addresses, and TCP/UDP ports, then verify traffic distribution.
- ABI tests should ensure serialized key buffers remain stable for known `dpkg_profile_cfg` inputs across compiler and endianness variations.

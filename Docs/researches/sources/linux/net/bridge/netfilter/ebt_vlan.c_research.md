# Research: sources/linux/net/bridge/netfilter/ebt_vlan.c

## Purpose
This file implements the legacy ebtables `vlan` match for 802.1Q VLAN-tagged bridge frames. It matches VLAN ID, user priority, and encapsulated protocol.

## Important APIs/data structures
The module registers `struct xt_match ebt_vlan_mt_reg` and consumes `struct ebt_vlan_info`. It reads either hardware-accelerated VLAN tags from the skb or an inline `struct vlan_hdr`.

## Control flow
Runtime extracts TCI and encapsulated protocol, computes VLAN ID and priority, then applies requested field checks with inversion. Validation requires the containing ebtables entry EtherType to be 802.1Q, rejects unknown bitmasks/inversion flags, checks VLAN ID and priority ranges, suppresses priority matching when a nonzero VLAN ID is specified, and rejects encapsulated protocol values below minimum Ethernet frame length.

## Dependencies
It depends on xtables, bridge ebtables, VLAN helpers, Ethernet constants, module parameters/debug logging, and UAPI `ebt_vlan.h`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_VLAN` and is used by legacy bridge rules matching tagged frames before or after VLAN acceleration normalization.

## Risks
The check accepts `info->id > VLAN_N_VID` as invalid, so boundary behavior should be reviewed against valid VLAN ID definitions. Priority matching is cleared when nonzero VID is specified to preserve legacy interpretation. Inline tag parsing must handle truncated VLAN headers safely.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_VLAN`. Runtime checks should cover hwaccel and inline VLAN tags, VLAN ID 0 and nonzero IDs, priority, encapsulated protocol, inversion, invalid EtherType, invalid priority, and truncated tag headers.

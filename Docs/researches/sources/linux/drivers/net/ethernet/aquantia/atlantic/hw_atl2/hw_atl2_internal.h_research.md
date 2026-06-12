# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_internal.h

## Purpose
This private header centralizes ATL2 constants that are not part of the public device binding API. It defines ring sizes, buffer limits, interrupt constants, RSS and TC limits, action resolver tag/action encodings, filter table indices, and ATL2 private per-device state.

## Important APIs/Data Structures
Important definitions include `HW_ATL2_MTU_JUMBO`, ring counts and descriptor sizes, `HW_ATL2_RSS_REDIRECTION_MAX`, `HW_ATL2_TC_MAX`, `HW_ATL2_RSS_MAX`, action resolver tag masks such as `HW_ATL2_RPF_TAG_UC_MASK`, index enum `HW_ATL2_RPF_ART_INDEX`, action macros `HW_ATL2_ACTION_DROP`, `HW_ATL2_ACTION_DISABLE`, `HW_ATL2_ACTION_ASSIGN_QUEUE`, and `HW_ATL2_ACTION_ASSIGN_TC`. `struct hw_atl2_priv` stores `last_stats` and `art_base_index`.

## Control Flow
There is no runtime flow in the header. It shapes control flow in `hw_atl2.c`: initialization offsets firmware-provided ART base by these enum values, VLAN and promiscuous filtering use the tag masks, and queue/TC logic uses the ring and TC limits.

## Dependencies
It includes `hw_atl2_utils.h` for `struct statistics_s` and relies on common macros such as `BIT`, `ALIGN`, `AQ_CFG_SKB_FRAGS_MAX`, and `AQ_HW_RXD_MULTIPLE` from the broader driver/kernel include context.

## Integration Points
This header is consumed by ATL2 implementation and firmware utility files. It links firmware-exposed action resolver capacity to driver-owned table entries and gives LLH writers the semantic masks needed for RPF behavior.

## Risks
Incorrect masks or index offsets can cause packets to be dropped, accepted, or steered to the wrong queue. The action encoding packs multiple fields into an 11-bit value; field width mistakes can corrupt resolver actions. `struct hw_atl2_priv` size is included in capabilities, so changes must remain aligned with allocation expectations.

## Test/Build Signals
Build validates macro availability and private structure sizing. Runtime validation includes correct multicast and VLAN filtering, PCP-to-TC assignment, RSS distribution, and stable stats deltas after firmware updates.

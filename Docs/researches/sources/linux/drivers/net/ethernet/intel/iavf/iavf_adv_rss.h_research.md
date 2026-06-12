# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_adv_rss.h

## Purpose
This header defines the iavf advanced RSS state machine, protocol header bitmasks, hash-field bitmasks, per-configuration bookkeeping structure, and helper prototypes.

## Important APIs/Data Structures
- `enum iavf_adv_rss_state_t` represents add request, add pending, delete request, delete pending, and active states.
- `enum iavf_adv_rss_flow_seg_hdr` defines supported packet segment headers for IPv4, IPv6, TCP, UDP, SCTP, GTPC, GTPC TEID, and several GTPU modes.
- Group masks `IAVF_ADV_RSS_FLOW_SEG_HDR_L3`, `_L4`, and `_GTP` classify header bits.
- `enum iavf_adv_rss_flow_field` assigns stable indexes for L3 addresses, L4 ports, and GTP TEID/QFI hash fields, with an explicit 64-bit maximum constraint.
- `IAVF_ADV_RSS_HASH_FLD_*` macros convert field indexes into a `u64` hash field mask.
- `struct iavf_adv_rss` stores state, list linkage, selected packet headers, hash fields, symmetric flag, and generated `virtchnl_rss_cfg`.
- Prototypes expose message filling, lookup by headers, and logging helpers.

## Control Flow
- The header has no executable flow, but its state enum drives advanced RSS request lifecycle: user request, pending PF operation, active configuration, and pending deletion.
- Bitmask group definitions drive validation and message construction in `iavf_adv_rss.c`.

## Dependencies
- Forward-declares `struct iavf_adapter`.
- Requires Linux bit/list types and virtchnl RSS structures via including translation units.

## Integration Points
- Included by `iavf.h`, making advanced RSS structures part of the main adapter state.
- Used by ethtool/RSS code and virtchnl adminq scheduling paths to track add/delete operations.

## Risks
- Hash field indexes must remain below 64 because masks are `u64`.
- Header and hash-field masks must stay semantically aligned with virtchnl protocol header support in the PF.
- State transitions are not enforced by the type system; list users must update `state` consistently with PF responses.

## Test/Build Signals
- Compile coverage checks that virtchnl RSS config type and list types are visible where needed.
- Runtime validation comes from advanced RSS add/delete operations, duplicate lookup behavior, and PF response handling.

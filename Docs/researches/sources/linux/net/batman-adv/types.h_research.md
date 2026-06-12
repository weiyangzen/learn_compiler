# Research: sources/linux/net/batman-adv/types.h

## Purpose
`types.h` centralizes internal batman-adv data structures. For this work item, its key role is defining the per-mesh TVLV lists and the TVLV container/handler records used by `tvlv.c`.

## Important APIs/data structures
The file defines broad subsystem types including `struct batadv_hard_iface`, `struct batadv_orig_node`, `struct batadv_neigh_node`, `struct batadv_priv`, algorithm callback tables, translation-table records, DAT records, multicast state, and gateway state. The TVLV-specific structures are `struct batadv_priv_tvlv`, `struct batadv_tvlv_container`, `struct batadv_tvlv_handler`, and `enum batadv_tvlv_handler_flags`. `struct batadv_priv` embeds `struct batadv_priv_tvlv tvlv`, making TVLV state per mesh interface.

## Control flow
This header has no control flow, but it shapes runtime ownership. `batadv_priv_tvlv` holds `container_list`, `handler_list`, and their locks. `batadv_tvlv_container` stores the advertised TVLV header, payload immediately after the struct allocation, and a `kref`. `batadv_tvlv_handler` stores callbacks, type/version keys, flags, a `kref`, and an RCU head.

## Dependencies
The header is intentionally guarded so only `main.h` can include it directly. It depends on Linux list, kref, mutex, netdevice, skb, spinlock, timer, workqueue, and batman-adv UAPI packet headers.

## Integration points
`tvlv.c` uses the TVLV structs directly. Other batman-adv modules use the broader structures to share mesh interface state, originator state, hard-interface state, and algorithm hooks. TVLV callbacks receive `struct batadv_priv` and often `struct batadv_orig_node`, which are defined here.

## Risks
Because this is a central type header, layout or semantic changes have high blast radius. The TVLV structures combine list membership, refcounting, and RCU freeing, so misuse can cause stale callback dispatch or use-after-free. The file also carries many conditional fields under feature Kconfig symbols, which can hide build issues in untested configurations.

## Test/build signals
The strongest signal is compiling batman-adv across feature combinations. TVLV-specific validation should exercise container replacement, handler unregister, OGM missing-container flags, and RCU-safe receive processing.

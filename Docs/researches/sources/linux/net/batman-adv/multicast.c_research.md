# Research: sources/linux/net/batman-adv/multicast.c

## Purpose
`multicast.c` implements multicast optimization state for batman-adv. It discovers local and bridged multicast listener announcements, publishes multicast TVLV flags, decides whether a multicast Ethernet frame can avoid classic flooding, forwards optimized multicast as unicasts when needed, maintains originator want-all/router capability lists, exposes multicast state through netlink, and cleans up multicast state on shutdown or originator purge.

## Important APIs and Data Structures
- Delayed work `bat_priv->mcast.work` periodically refreshes multicast listener announcements and TVLV flags.
- `struct batadv_mcast_mla_flags` tracks local multicast support, bridge presence, querier state, and advertised TVLV flags.
- `bat_priv->mcast.mla_list` stores locally announced multicast MACs reflected into TT.
- Want lists and counters track remote originators interested in all unsnoopable, IPv4, IPv6, router IPv4, router IPv6 traffic, and originators without multicast packet-type capability.
- Exported APIs include `batadv_mcast_init()`, `batadv_mcast_free()`, `batadv_mcast_forw_mode()`, `batadv_mcast_forw_send()`, `batadv_mcast_mesh_info_put()`, `batadv_mcast_flags_dump()`, and `batadv_mcast_purge_orig()`.

## Control Flow
- The periodic worker computes router and forwarding capability flags, detects bridge/querier state, collects IPv4/IPv6 listeners from the mesh/bridge, collects adjacent bridge multicast listeners, retracts outdated TT multicast announcements, adds new TT announcements, updates the multicast TVLV container, frees the temporary list, and reschedules itself.
- Forwarding-mode selection first rejects disabled multicast optimization, unsupported protocols, IGMP/MLD reports, invalid IPv6 multicast scopes, and allocation failures. It then counts TT recipients, want-all IP nodes, unsnoopable recipients, and multicast-router recipients. Zero recipients yields drop, unsnoopable recipients force broadcast, otherwise the count is used to choose native multicast packet, unicast fanout, or broadcast.
- Unicast fanout forwarding sends skb copies to TT interested originators, protocol-specific want-all lists, and router lists when routable, then consumes the original skb.
- TVLV OGM handling extracts remote multicast flags, applies compatibility defaults for originators without multicast TVLV support, normalizes redundant router flags, updates capability bits, updates want lists/counters under the originator multicast lock, and stores the new flag byte.
- Free cancels multicast work, unregisters TVLV container/handlers, and retracts all local multicast TT announcements.

## Dependencies
- Depends on bridge multicast APIs, IPv4/IPv6 multicast helpers, IGMP/MLD validators, netdevice upper/master traversal, RCU, hlist/list primitives, netlink, workqueues, and skb helpers.
- Integrates with BLA, hard-interface MTU/capability state, TT local/global tables, TVLV registration, send path, logging, originator state, and generic netlink.
- Native batman-adv multicast packet construction/parsing is delegated to `multicast_forw.c`.

## Integration Points
- `mesh-interface.c` calls `batadv_mcast_forw_mode()`, `batadv_mcast_forw_send()`, and `batadv_mcast_forw_mcsend()` from the transmit path.
- `main.c` initializes and frees multicast state during mesh lifecycle.
- `netlink.c` includes local multicast flags in mesh info and exposes `BATADV_CMD_GET_MCAST_FLAGS` through `batadv_mcast_flags_dump()`.
- `originator.c` calls `batadv_mcast_purge_orig()` when an originator is released.
- TVLV handlers connect multicast state to OGM capability advertisement and multicast tracker packet handling.

## Risks
- Bridge and multicast listener discovery depends on RCU-held device relationships and bridge snooping semantics; stale or missing bridge state can force flooding or suppress intended optimization.
- Want-list counters must remain synchronized with hlist membership under `mcast_handler_lock` and `want_lists_lock`; mismatches directly affect forwarding mode decisions.
- Allocation failures during listener collection lead to skipped updates, potentially leaving older multicast state advertised until the next successful worker run.
- The code intentionally treats nodes without multicast TVLV support as wanting all IPv4/IPv6 traffic, which preserves compatibility but increases flooding/unicast fanout.
- Unsnoopable traffic forces broadcast when any unsnoopable recipient exists; changes here risk breaking link-local multicast behavior behind bridges.

## Test and Build Signals
- Build should be checked with multicast enabled and disabled; `multicast.h` supplies stubs when disabled.
- Runtime validation should include mesh with no listeners, IPv4/IPv6 listeners on mesh and bridge devices, bridge querier appearance/disappearance, IGMP/MLD reports forcing classic behavior, fanout threshold changes, native multicast packet capability changes, and originator purge updating want-list counters.
- Netlink tests should verify mesh multicast flag fields and multicast flag dumps for originators with and without multicast capability initialized.

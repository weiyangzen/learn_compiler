# Research: sources/linux/net/batman-adv/translation-table.c

## Purpose

`translation-table.c` implements the batman-adv translation table (TT): local client learning, global client knowledge from remote originators, TT versioning, CRC consistency checks, TVLV request/response exchange, client roaming handling, AP isolation decisions, netlink dumps, periodic purging, and cache lifecycle.

## Important APIs/data structures

Public APIs include `batadv_tt_init()`, `batadv_tt_free()`, `batadv_tt_local_add()`, `batadv_tt_local_remove()`, `batadv_tt_local_dump()`, `batadv_tt_global_dump()`, `batadv_tt_global_hash_find()`, `batadv_tt_global_hash_count()`, `batadv_tt_global_del_orig()`, `batadv_transtable_search()`, `batadv_is_my_client()`, `batadv_is_ap_isolated()`, `batadv_tt_local_commit_changes()`, roaming checks, temporary global entry addition, MTU resize, isolation query, and cache init/destroy.

The core objects are local and global TT entries sharing `struct batadv_tt_common_entry`, global originator-list entries, local change nodes, TT request nodes, roam-rate nodes, per-mesh `bat_priv->tt` state, per-VLAN TT counters/CRCs, and TVLV TT/roam packet payloads. Hash tables store local and global client entries keyed by MAC and VLAN.

## Control flow

Local learning begins in `batadv_tt_local_add()`. It updates existing entries, creates new entries if the full-table response would still fit the packet-size limit, tracks dynamic WIFI and isolation flags, records local change events, and sends roaming advertisements when a global entry shows the client was previously remote. `batadv_tt_local_remove()` marks established clients pending so they remain available for consistency until the next commit, while newly added clients can be removed immediately.

`batadv_tt_local_commit_changes()` clears NEW flags, purges pending clients, recomputes local CRCs, increments the local TTVN, and updates the TT TVLV container. `batadv_tt_tvlv_container_update()` encodes either the current diff or an empty diff, stores the last changeset for later requests, and registers the TVLV container.

Remote state is updated from OGM TVLVs through `batadv_tt_tvlv_ogm_handler_v1()` and `batadv_tt_update_orig()`. If the incoming TTVN follows the known version and carries changes, those changes are applied and CRCs are checked. Missing changes, skipped versions, or CRC mismatches trigger `batadv_send_tt_request()`. Unicast TT TVLVs either produce TT responses, forward requests/responses, or process responses through `batadv_handle_tt_response()`. Full responses purge the old global table for that originator before filling it.

Client lookup uses `batadv_transtable_search()`, which checks optional AP isolation, finds the global entry for a destination, selects the best advertising originator using router quality, and returns a referenced originator. Roaming uses `batadv_send_roam_adv()`, roam-count limiting, global/local ROAM flags, and timeout purging to redirect traffic during movement.

## Dependencies

This file depends on Linux hash/list/RCU/kref/spinlock/slab/netlink/workqueue/CRC primitives. Internal dependencies include BLA, hard-interface, hash utilities, logging, mesh interface VLAN state, netlink family support, originator state, and TVLV registration/unicast sending.

## Integration points

`send.c` resolves destinations with `batadv_transtable_search()` and checks roaming via `batadv_tt_global_client_is_roaming()`. `routing.c` checks local and global roaming while rerouting unicast packets and deletes global TT entries on route deletion. Mesh setup and teardown call `batadv_tt_init()` and `batadv_tt_free()`. Netlink dumps expose local/global table state. TVLV handlers integrate TT state into OGMs and unicast control packets.

## Risks

This file has high concurrency and consistency risk. Entries are protected by hash bucket locks, RCU, krefs, per-entry list locks, and commit locks. Incorrect reference handling can leak entries or free them while visible. TTVN/CRC logic must distinguish missing diffs from wraparound and stale full tables. TVLV length arithmetic must avoid overflow and packet-size violations. Roaming flags intentionally keep otherwise stale entries for consistency, so lookup and purge logic must interpret flags correctly. AP isolation depends on local/global flag synchronization.

## Test/build signals

Build signals include successful cache creation/destruction paths and TVLV handler registration. Runtime signals include local client add/remove events, TTVN increments, TT TVLV updates, full and diff TT request/response exchange, CRC mismatch recovery, roaming advertisement send/receive counters, temporary-entry timeout, netlink local/global dumps, MTU-triggered local TT resize, AP isolation drops, and clean table teardown with delayed purge work canceled.

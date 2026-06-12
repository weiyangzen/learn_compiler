# Research: sources/linux/net/mac80211/mesh.h

## Purpose

`mesh.h` is the local mac80211 mesh subsystem contract. It defines the shared path-selection, peer-link, mesh power-save, fast-xmit cache, and synchronization data structures used by the mesh implementation files. It also declares the public and private mesh entry points that bind mesh frame construction, HWMP path discovery, path table management, peer link management, MPS, and TSF synchronization into the rest of mac80211.

## Important APIs and Data Structures

- `enum mesh_path_flags` models the lifecycle of a mesh route: active, resolving, sequence-number-valid, fixed/manual, resolved, queued PREQ, and deleted.
- `enum mesh_deferred_task_flags` names work bits consumed by mesh work processing: housekeeping, root announcements, drift adjustment, and MBSS change notification.
- `struct mesh_path` is the central route/proxy record. It stores destination/proxy addresses, rhashtable and walk-list membership, next-hop `sta_info`, path-discovery timer, unresolved-frame queue, sequence/metric/hop/expiry state, RANN root/gate metadata, and `state_lock`.
- `enum ieee80211_mesh_fast_tx_type`, `struct ieee80211_mesh_fast_tx_key`, and `struct ieee80211_mesh_fast_tx` define the mesh-specific fast transmit cache keyed by Ethernet destination and traffic type.
- `struct rmc_entry` and `struct mesh_rmc` describe the recent multicast cache used to suppress duplicated mesh multicast frames.
- Capacity and timeout constants include `MESH_MAX_PLINKS`, `MESH_MAX_MPATHS`, `MESH_FRAME_QUEUE_LEN`, `MESH_PATH_EXPIRE`, `MESH_FAST_TX_CACHE_*`, and RMC limits.
- Declared APIs cover mesh IE construction, mesh start/stop, root setup, mesh sync operation lookup, MPS state and frame handling, HWMP next-hop/path handling, peer-link FSM entry points, path table lifetime, fast-xmit cache management, and compile-time stubs when `CONFIG_MAC80211_MESH` is disabled.

## Control Flow

The header does not execute logic directly, but it defines the control surface used by the mesh subsystem. Mesh interface setup initializes path tables and mesh state through declarations such as `ieee80211_mesh_init_sdata()`, `ieee80211_start_mesh()`, and `mesh_pathtbl_init()`. TX paths call `mesh_nexthop_lookup()` or `mesh_nexthop_resolve()` to fill RA/TA or start HWMP discovery. RX management paths call `mesh_rx_path_sel_frame()` for HWMP and `mesh_rx_plink_frame()` for peer links. Peer-link transitions call path flushing and MPS updates through the declared plink and MPS helpers. Periodic mesh work invokes expiry, root-frame transmission, fast-tx GC, and sync adjustment.

Inline helpers supply small state transitions: established-plink count updates also request beacon changes, `mesh_plink_availables()` gates automatic peering against configured and global station limits, `mesh_path_activate()` sets active/resolved bits, and `mesh_path_sel_is_hwmp()` checks the configured path protocol. The `CONFIG_MAC80211_MESH` branch exposes real helpers only when mesh support is built.

## Dependencies

`mesh.h` depends on kernel types, `jhash`, and mac80211 internals from `ieee80211_i.h`. Its types refer to `ieee80211_sub_if_data`, `ieee80211_if_mesh`, `ieee80211_local`, `sta_info`, `ieee80211_mgmt`, `ieee80211_hdr`, `ieee80211s_hdr`, `sk_buff`, timer, RCU, hlist, rhashtable, and cfg80211/nl80211 mesh constants. The prototypes also depend on IE parsing structures such as `struct ieee802_11_elems` and driver-facing BSS change flags.

## Integration Points

- `mesh_hwmp.c` consumes `struct mesh_path`, path flags, path table APIs, MPS frame flagging, and HWMP declarations.
- `mesh_pathtbl.c` implements most mesh path, MPP path, gate, pending-queue, and fast-tx cache declarations.
- `mesh_plink.c` implements the peer-link APIs and uses path/MPS declarations to flush routes and update beacon-visible state.
- `mesh_ps.c` implements the MPS declarations and is called from TX, RX, plink, and path assignment paths.
- `mesh_sync.c` implements `ieee80211_mesh_sync_ops_get()` and `mesh_sync_adjust_tsf()`.
- Other mac80211 mesh code, outside this file set, is expected to implement IE construction, start/stop, RMC, MBSS notifications, and fast-xmit transmit use.

## Risks

- `struct mesh_path` is RCU-visible while containing mutable state guarded by `state_lock`; users must obey the documented lock/RCU expectations or risk stale next-hop use, invalid gate list membership, or pending queue races.
- Path flags are bitfields on an enum and are updated from timers, RX handlers, TX resolution, and table deletion. Missing a flag transition can strand queued frames or keep stale fast-tx entries alive.
- Fast-tx entries cache pointers to `mesh_path` and optional MPP paths, so path deletion and route changes must flush cache entries reliably.
- Capacity constants shape denial-of-service behavior: small unresolved queues drop frames, while path/plink caps reject new routes or peers.
- Compile-time stubs under non-mesh builds intentionally make path-selection checks false; callers must tolerate no-op flushing when mesh is disabled.

## Test and Build Signals

Relevant build signals are kernel compilation with `CONFIG_MAC80211_MESH=y/m` and without it, because this header exposes both real declarations and stubs. Runtime validation should exercise mesh interface start/stop, peer establishment/deactivation, HWMP PREQ/PREP/PERR/RANN handling, unresolved-frame queueing, gate fallback, MPP proxy entries, MPS transitions, fast-xmit cache flushes, and TSF sync work. Lockdep, RCU debug, KASAN, and timer debugging are useful because this header’s contracts are mostly synchronization and lifetime contracts rather than standalone algorithms.

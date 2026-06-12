# Research: sources/linux/net/mac80211/mesh.c

## Purpose

`mesh.c` implements mac80211 mesh interface support: mesh identity matching, peer-link acceptance signaling, recent multicast cache, beacon/probe IE construction, fast mesh TX, mesh header/address construction, housekeeping/root path timers, mesh start/stop, mesh CSA handling, queued mesh management RX, mesh work dispatch, and mesh per-interface initialization/teardown.

## Important APIs/Data Structures

- `struct ieee80211_if_mesh` stores mesh configuration, mesh ID, work flags, timers, beacon pointer, recent multicast cache, path state, power-save state, CSA state, and synchronization hooks.
- `struct mesh_rmc` and `struct rmc_entry` implement the recent multicast cache using hash buckets allocated from `rm_cache`.
- Beacon data is built into `struct beacon_data` and installed through RCU.
- Public mesh lifecycle functions include `ieee80211_mesh_init_sdata()`, `ieee80211_start_mesh()`, `ieee80211_stop_mesh()`, `ieee80211_mesh_teardown_sdata()`, and `ieee80211_mesh_work()`.
- IE builder functions include mesh ID/config, RSN/vendor, DS params, HT/VHT/HE/EHT capability and operation, and 6 GHz HE capability builders.
- CSA functions include `ieee80211_mesh_csa_beacon()`, `ieee80211_mesh_finish_csa()`, and internal CSA parsing/forwarding helpers.

## Control Flow

Mesh module setup creates the recent-multicast cache slab on first mesh initialization; stop destroys it if allocated. Per-interface initialization sets timers, mesh defaults, RMC, path tables, queues, locks, beacon pointer, CSA role, and BSSID.

Starting mesh increments receive filter/allmulti counters, configures filters, initializes synchronization and root-path work, enables beaconing, updates local mesh power-save status, builds the initial beacon, recalculates DTIM, notifies link info changes, and turns carrier on. Stopping mesh turns carrier off, flushes STAs/keys/paths, disables beaconing, removes RCU beacon data, purges buffered multicast frames, deletes timers, clears work flags, and restores filter counters.

Beacon construction allocates a beacon buffer and temporary SKB, builds the management header and head IEs, optionally inserts CSA/MCSP/wide-bandwidth switch elements, copies head data, builds tail IEs including security, rate, mesh, awake-window, HT/VHT/HE/EHT, and vendor elements, updates BSS HE/EHT params, stores the mesh config pointer, and publishes the new beacon with RCU.

Queued management RX handles probe responses/beacons, probe requests, and action frames. Beacon/probe response processing parses elements, verifies mesh/security/channel compatibility, updates neighbours, processes CSA if not locally initiated, and feeds sync ops. Probe requests matching the mesh ID get a probe response cloned from current beacon data. Action frames route peer-link, path selection, and spectrum-management CSA frames.

Fast TX checks for unsupported cases, validates unicast Ethernet frames, resolves a fast mesh path entry and next hop, handles checksum help and aggregation state, prepends cached mesh/802.11 headers, refreshes sequence/TTL/address-extension fields, and transmits through `__ieee80211_xmit_fast()`.

## Dependencies

The file depends on `ieee80211_i.h`, `mesh.h`, WME, driver ops, cfg80211 channel/regulatory helpers, skb allocation, unaligned access, timers, RCU, station/path/peering helpers, mesh sync/path modules, and link-info notification.

## Integration Points

- Interface lifecycle in `iface.c` calls mesh init, start, stop, work, and teardown functions.
- Driver/cfg80211 integration occurs through link info notifications, channel switch requests, radar events, beacon updates, and TX.
- Station integration covers peer-link cleanup, neighbour update, station expiry, and aggregation-aware fast TX.
- Key integration occurs during mesh stop through `ieee80211_free_keys()`.
- Path selection and forwarding integrate with mesh path table, HWMP root frames, recent multicast cache, and fast TX cache.

## Risks

- Beacon data is RCU-published and rebuilt in response to many change bits; failed rebuilds intentionally keep the old beacon, but callers must handle unchanged state.
- Mesh CSA processing must validate TTL, precedence value, DFS/regulatory requirements, channel usability, and repeated announcements to avoid loops or illegal channels.
- Recent multicast cache allocation failures return "not duplicate" behavior, so memory pressure can reduce duplicate suppression.
- Start/stop filter counter increments/decrements must stay balanced or receive filters/allmulti state will drift.
- Fast TX bypasses slower path checks and therefore rejects many cases conservatively; incorrect cache contents or headroom assumptions can corrupt TX frames.

## Test/Build Signals

- Build coverage should include `CONFIG_MAC80211_MESH`, 6 GHz, HE/EHT, CSA, mesh security, and mesh power-save paths.
- Runtime signals include warnings for missing channel context, invalid CSA channels, failed beacon rebuilds, and mesh interface shutdown with pending state.
- Functional tests should cover mesh start/stop, beacon/probe response content, peer matching, RMC duplicate detection and expiry, neighbour update from beacons, path/root timers, fast TX eligibility, CSA initiation/repetition/finish, and management action routing.

# Research: sources/linux/net/mac80211/mesh_plink.c

## Purpose

`mesh_plink.c` implements mesh peer link management for mac80211 when userspace is not handling MPM. It discovers or allocates mesh `sta_info` entries, sends mesh peering open/confirm/close action frames, runs the peer-link finite state machine, handles retry/confirm/holding timers, updates beacon-visible MBSS state, and coordinates path flushing and mesh power-save state when peers become established or leave.

## Important APIs and Data Structures

- `enum plink_event` normalizes received peering frames into accepted, rejected, or ignored open/confirm/close events.
- `mplstates` and `mplevents` provide debug names for `NL80211_PLINK_*` states and internal events.
- `mesh_plink_frame_tx()` builds self-protected mesh peering management action frames, including capabilities, rates, mesh ID/config, RSN, HT/VHT/HE/EHT elements, vendor IEs, AID, peer management IE, and close reason.
- `mesh_neighbour_update()` updates or creates neighbor station state from beacon/probe information and may auto-open a peer link.
- `mesh_rx_plink_frame()` parses incoming self-protected peering frames and calls the internal frame processor.
- `mesh_plink_fsm()` implements state transitions for LISTEN, OPN-SNT, OPN-RCVD, CNF-RCVD, ESTAB, and HOLDING.
- `mesh_plink_timer()` handles retry, confirm, and holding timeouts.
- Public controls include `mesh_plink_open()`, `mesh_plink_deactivate()`, and `mesh_plink_block()`.
- Helper routines update ERP short slot time and HT protection mode based on established peers.

## Control Flow

Neighbor discovery starts in `mesh_neighbour_update()`. It obtains a station through `mesh_sta_info_get()`, which either updates an existing `sta_info` under RCU or allocates/inserts a new one when kernel MPM is allowed. Station initialization records supported rates and HT/VHT/HE/EHT capabilities, updates rate control, and marks beacon data processed. If the peer accepts plinks, local policy allows plinks, auto-open is enabled, and RSSI passes the configured threshold, `mesh_plink_open()` sends an OPEN frame and starts the retry timer.

Incoming peering frames enter `mesh_rx_plink_frame()`, which ignores userspace-MPM and multicast destinations, adjusts parsing for confirm AID placement, parses IEs, and calls `mesh_process_plink_frame()`. That function validates peering IE length, security compatibility, required mesh ID/config IEs, and LLID/PLID values. It derives an event through `mesh_plink_get_event()`, allocates a peer for acceptable opens when needed, records peer/local IDs, records peer AID on accepted confirms, and advances `mesh_plink_fsm()`.

The FSM mutates state under `sta->mesh->plink_lock` and emits follow-up action frames after releasing the lock. Establishment deletes the timer, enters `NL80211_PLINK_ESTAB`, increments established count, updates accept-plinks/beacon state, recalculates HT protection and short-slot mode, updates MPS peer status, and applies configured local power mode. Close or timeout moves the link into HOLDING and schedules the holding timer; established close also deactivates MPS, updates beacon flags, and flushes mesh paths by next hop.

The timer handles retry backoff for open states, confirm timeout, and holding-state reset back to LISTEN. Manual deactivate and block paths call the same lower-level deactivation logic, send close frames when kernel MPM owns the link, delete timers, flush paths, and synchronize network readers before the peer can be considered fully unreachable.

## Dependencies

This file depends on mac80211 internals from `ieee80211_i.h`, rate-control helpers from `rate.h`, mesh declarations from `mesh.h`, kernel random/RCU/GFP helpers, station management, IE parsing, and skb TX. It calls mesh IE construction helpers declared in `mesh.h`, path flushing from `mesh_pathtbl.c`, and MPS helpers from `mesh_ps.c`.

## Integration Points

- Beacon/probe RX paths feed `mesh_neighbour_update()` with parsed IEs and RSSI.
- Self-protected action RX paths feed `mesh_rx_plink_frame()`.
- HWMP and path tables depend on `NL80211_PLINK_ESTAB`; route learning and next-hop use are rejected for non-established peers.
- Path table integration is explicit through `mesh_path_flush_by_nexthop()` when a peer is deactivated, blocked, or leaves ESTAB.
- MPS integration occurs during peering, establishment, deactivation, and beacon-triggered frame release.
- MBSS/beacon integration occurs through changed flags returned by plink count, accept-plinks, HT protection, short-slot, and MPS updates, then passed to `ieee80211_mbss_info_change_notify()`.
- Userspace MPM/security modes divert station allocation to `cfg80211_notify_new_peer_candidate()` instead of kernel-managed plink creation.

## Risks

- The FSM mixes RCU station lookup with allocations that temporarily drop and reacquire RCU. Incorrect control flow can double-unlock or use a station pointer outside protection.
- LLID/PLID matching intentionally relaxes close handling for established links to avoid livelock; this differs from strict standard behavior and must remain deliberate.
- Timers can race with state transitions; the handler checks adjusted/deleted timers, but lock discipline around `plink_lock` is critical.
- `mesh_plink_frame_tx()` estimates skb size across many optional IEs. New IEs or length helpers must keep tailroom calculations aligned with actual emission.
- Capability/rate updates are skipped after established beacon processing; changing peer capabilities mid-link may not be reflected.
- Deactivation must flush mesh paths and wait for network readers so stale next-hop station pointers are not used after peer teardown.

## Test and Build Signals

Build signals include action-frame layout, optional HE/EHT IE length handling, timer APIs, and fallthrough annotations. Runtime tests should cover automatic and manual peering, open/confirm/close permutations, retries and confirm timeout, holding timeout reset, RSSI threshold rejection, userspace MPM candidate notification, secure-peer rejection in open meshes, plink capacity exhaustion, HT/ERP beacon changes as peers join/leave, MPS state transitions, and path flushing on established peer loss. Lockdep, timer debug, RCU debug, and management-frame capture are valuable validation tools.

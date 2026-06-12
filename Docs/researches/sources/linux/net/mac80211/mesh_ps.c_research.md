# Research: sources/linux/net/mac80211/mesh_ps.c

## Purpose

`mesh_ps.c` implements IEEE 802.11 mesh power save handling for mac80211. It tracks local peer-specific and non-peer power modes, interprets peer power-save bits from received frames, sets power-save flags on transmitted mesh frames, manages buffering state for sleeping mesh peers, and opens/closes Mesh Peer Service Periods (MPSPs) using QoS Null trigger frames.

## Important APIs and Data Structures

- `mps_qos_null_get()` creates pre-addressed mesh QoS Null frames carrying current mesh power-save flags.
- `mps_qos_null_tx()` announces peer-specific local power mode transitions.
- `ieee80211_mps_local_status_update()` derives the local non-peer power mode and beacon-visible sleeping-peer counters from current peer states.
- `ieee80211_mps_set_sta_local_pm()` changes local peer-specific PM and sends a QoS Null announcement for established peers.
- `ieee80211_mps_set_frame_flags()` sets the frame-control PM bit and mesh PS level bit in QoS control for outgoing frames.
- `ieee80211_mps_sta_status_update()` updates whether frames to a peer should be power-save buffered and adjusts MPSP owner/recipient flags.
- `ieee80211_mps_rx_h_sta_process()` interprets received frame PM/QoS bits as peer-specific or non-peer power mode.
- `ieee80211_mpsp_trigger_process()` tracks MPSP owner/recipient state from transmitted or received QoS control RSPI/EOSP bits.
- `ieee80211_mps_frame_release()` decides when to trigger or deliver buffered frames based on TIM, awake-window, local buffers, and peer-link state.

## Control Flow

Local PM changes flow through `ieee80211_mps_set_sta_local_pm()`. When the requested mode differs, it updates `sta->mesh->local_pm`, sends a QoS Null announcement if the peer link is established, and recomputes non-peer mode through `ieee80211_mps_local_status_update()`. That recomputation scans local mesh stations: active peering forces non-peer active mode, any established light/deep sleep peer forces non-peer deep sleep, and otherwise the configured default applies. Beacon changes are requested when mode or sleeping-peer counters change.

TX frame preparation calls `ieee80211_mps_set_frame_flags()`. Individually addressed QoS frames to established peers use peer-specific local PM; group or management/non-QoS frames use non-peer PM. The function sets or clears the 802.11 PM bit and sets the mesh PS level bit for deep sleep cases.

RX handling calls `ieee80211_mps_rx_h_sta_process()`. Unicast QoS data/null frames update peer-specific PM and may process MPSP trigger bits. Other frames update only the peer's non-peer PM. Both peer and non-peer PM updates call `ieee80211_mps_sta_status_update()`, which toggles `WLAN_STA_PS_STA`, increments PS counters on sleep entry, wakes/delivers on active entry, and clears MPSP flags when no longer valid.

Frame release is driven by beacons/probe responses and trigger frames. `ieee80211_mps_frame_release()` checks whether an established peer's TIM indicates buffered frames and whether local buffers have frames for that peer. Sleeping peers without a nonzero awake window are skipped. Established peers are triggered with QoS Nulls carrying RSPI/EOSP state; non-peers receive at most one buffered frame. `mps_frame_deliver()` drains per-AC filtered/PS queues, marks More Data and EOSP on the final QoS frame, appends a QoS Null if needed to terminate an MPSP, submits pending skbs, and recalculates TIM.

## Dependencies

This file depends on `mesh.h`, `wme.h`, mac80211 skb/TX/station power-save queues, QoS control helpers, mesh address filling, TIM parsing, and station flag/counter helpers. It is called from peer-link establishment/deactivation, path next-hop assignment, HWMP deferred management frame preparation, TX status trigger processing, and RX mesh data handling.

## Integration Points

- `mesh_plink.c` calls MPS helpers when links begin peering, become established, deactivate, or process beacon/probe information.
- `mesh_hwmp.c` and `mesh_pathtbl.c` call `ieee80211_mps_set_frame_flags()` for HWMP management frames and queued data frames whose next hop is assigned.
- RX data handling calls `ieee80211_mps_rx_h_sta_process()` to keep peer PM state current.
- TX status handling calls `ieee80211_mpsp_trigger_process()` with `tx=true` to update MPSP state after trigger or EOSP frames are acknowledged.
- mac80211 power-save buffering uses `sta->ps_tx_buf`, `sta->tx_filtered`, `local->total_ps_buffered`, `WLAN_STA_PS_STA`, and wakeup delivery helpers.

## Risks

- `ieee80211_mps_set_frame_flags()` requires a `sta` for unicast QoS frames; missing it only warns and returns, which can leave outgoing frames without correct PM signaling.
- MPSP state is encoded in QoS control bits and station flags. Incorrect RSPI/EOSP handling can leave service periods open or prevent buffered delivery.
- `mps_frame_deliver()` drains multiple AC queues and updates global buffered counts; counter mismatches can affect TIM and buffering behavior.
- Awake-window handling is conservative and does not evaluate window duration, so timing-sensitive peers may receive fewer frames than theoretically possible.
- Local non-peer mode depends on scanning all local mesh stations; stale plink or local_pm state can cause beacon-visible PM mode errors.
- QoS Null trigger allocation failures silently skip announcements or service-period closure.

## Test and Build Signals

Build signals include QoS header access, station flag helpers, and mesh address helper compatibility. Runtime tests should cover local PM changes, peer PM parsing for active/light/deep sleep, non-peer PM changes from management/group frames, MPSP trigger ownership and recipient transitions, EOSP clearing, buffered frame delivery across ACs, TIM-driven trigger sending, awake-window zero suppression, plink establishment/deactivation MPS updates, and correct PM/PSL bits on data and QoS Null frames.

# Research: sources/linux/net/mac80211/scan.c

## Purpose

`scan.c` implements mac80211 scanning. It updates BSS entries from received beacons/probe responses, starts and completes hardware and software scans, runs the software scan state machine, handles deferred/cancelled scans, and manages scheduled scan start/stop/result notifications. It is the bridge between cfg80211 scan requests, mac80211 interface/channel state, and low-level driver scan callbacks.

## Important APIs and Data Structures

- BSS update APIs: `ieee80211_rx_bss_put()`, `ieee80211_inform_bss()`, and `ieee80211_bss_info_update()`.
- RX scan hook: `ieee80211_scan_rx()` processes beacons, S1G beacons, and probe responses observed in the normal RX path.
- Scan lifecycle APIs: `ieee80211_request_scan()`, `ieee80211_request_ibss_scan()`, `ieee80211_scan_cancel()`, `ieee80211_scan_completed()`, and `ieee80211_run_deferred_scan()`.
- Scheduled scan APIs: `__ieee80211_request_sched_scan_start()`, `ieee80211_request_sched_scan_start()`, `ieee80211_request_sched_scan_stop()`, `ieee80211_sched_scan_results()`, `ieee80211_sched_scan_end()`, `ieee80211_sched_scan_stopped_work()`, and `ieee80211_sched_scan_stopped()`.
- Core state lives in `struct ieee80211_local`: `scan_req`, `scan_sdata`, `sched_scan_req`, `sched_scan_sdata`, `scanning` bitfield, `scan_work`, `scan_chandef`, `scan_channel_idx`, `next_scan_state`, `hw_scan_req`, and scan IE buffers.
- External request structures are `struct cfg80211_scan_request`, `struct cfg80211_sched_scan_request`, `struct cfg80211_scan_info`, and BSS objects from cfg80211.

## Control Flow

Incoming beacon/probe response handling starts in `ieee80211_scan_rx()`, called by the general RX path. It accepts only probe responses, normal beacons, and S1G beacons, verifies minimum header length, upgrades passive scans to active scanning when a beacon is observed on no-IR/radar channels, maps RX status to a channel, filters probe responses by destination address and random-address scan flags, rejects non-broadcast non-S1G beacons, and updates cfg80211/mac80211 BSS state through `ieee80211_bss_info_update()`.

`ieee80211_bss_info_update()` builds cfg80211 inform metadata from RX status, including signal, channel, boot time, and optional parent TSF/BSSID for associated station scans. It calls `cfg80211_inform_bss_frame_data()`, which invokes `ieee80211_inform_bss()` to parse elements and update mac80211-private BSS fields such as corrupt beacon/probe-response flags, ERP, supported rates, WMM/uAPSD state, beacon rate, timestamps, and VHT capability information.

Scan requests enter through `ieee80211_request_scan()` or internal IBSS scan setup in `ieee80211_request_ibss_scan()`, then go to `__ieee80211_start_scan()`. This routine rejects concurrent scans, validates MLO TSF-report link ids, checks CAC/radar/remain-on-channel constraints, optionally defers by storing the request, prepares hardware scan request buffers and probe-request IEs when driver `hw_scan` is available, chooses a randomized or interface scan address, and starts hardware, on-channel software, or normal software scanning.

Hardware scans use `ieee80211_prep_hw_scan()` to split per band unless the hardware supports single scan over all bands. It builds per-band probe request IEs with `ieee80211_build_preq_ies()` and starts the driver via `drv_hw_scan()`. Completion is signaled by the driver through exported `ieee80211_scan_completed()`, which records completion flags and schedules `scan_work`; `__ieee80211_scan_completed()` then frees request state, reports to cfg80211, restores channel/filter/power state, notifies MLME/IBSS, requeues interface work, and starts deferred remain-on-channel work.

Software scans are driven by `ieee80211_scan_work()` and `local->next_scan_state`. The state machine cycles through decision, set-channel, send-probe, suspend, resume, and abort. It respects associated station latency by suspending after off-channel time or pending TX, uses passive dwell on no-IR/radar/no-SSID channels, sends active probe requests with `ieee80211_scan_state_send_probe()`, and completes when all channels have been scanned.

Scan cancellation in `ieee80211_scan_cancel()` treats hardware scans carefully: it marks cancellation and calls `drv_cancel_hw_scan()` when available, relying on the driver to report completion. Software/deferred scans cancel `scan_work` and complete as aborted.

Scheduled scan start builds per-band probe IEs in `__ieee80211_request_sched_scan_start()`, calls `drv_sched_scan_start()`, and stores RCU pointers on success. Stop and end paths clear those pointers and notify cfg80211 through `cfg80211_sched_scan_stopped_locked()` or `cfg80211_sched_scan_results()`.

## Dependencies

- cfg80211 APIs for BSS inform/put, scan completion, scheduled scan result/stop notification, channel permission checks, and wireless device channel policy.
- Driver operations from `driver-ops.h`: `drv_hw_scan()`, `drv_cancel_hw_scan()`, `drv_sw_scan_start()`, `drv_sw_scan_complete()`, `drv_sched_scan_start()`, and `drv_sched_scan_stop()`.
- mac80211 internal channel, filter, idle, offchannel, MLME, IBSS, mesh, and probe-request IE builders from `ieee80211_i.h` and `mesh.h`.
- Kernel networking and synchronization primitives: RCU, wiphy work/delayed work, jiffies, random address generation, qdisc TX queue checks, and memory allocation.

## Integration Points

- `rx.c` calls `ieee80211_scan_rx()` for received beacon/probe-response frames.
- cfg80211 scan requests enter via mac80211 ops wrappers that call `ieee80211_request_scan()` or scheduled scan functions.
- Low-level drivers receive prepared hardware/scheduled scan requests and report completion/results through exported callbacks.
- MLME and IBSS code are notified after scan completion so association/join work can continue.
- Channel/offchannel management is integrated through `ieee80211_offchannel_stop_vifs()`, `ieee80211_offchannel_return()`, `ieee80211_hw_conf_chan()`, `ieee80211_start_next_roc()`, and filter reconfiguration.
- Internal IBSS scan requests reuse `local->int_scan_req` and are excluded from cfg80211 `scan_done()` reporting.

## Risks

- Scan state is split across RCU pointers, bit flags, delayed work, and driver callbacks; cancellation/completion ordering is delicate, especially for hardware scans.
- Multi-band hardware scanning mutates one `hw_scan_req` across bands; failed preparation or cancellation must not leave stale request data.
- Passive-to-active upgrade depends on beacon reception and `SCAN_BEACON_WAIT`/`SCAN_BEACON_DONE` bit transitions.
- MLO TSF reporting and probe-response address filtering must handle link addresses as well as MLD addresses.
- Software scanning can disrupt associated traffic; the decision state tries to bound off-channel latency but can abort low-priority scans under traffic.
- BSS information is updated from parsed IEs and partially preserves older valid data on parse errors; this reduces churn but can keep stale fields when frames are corrupt.
- S1G scan handling has special minimum-header and 1 MHz primary-channel behavior.

## Test and Build Signals

- Exported symbols `ieee80211_scan_completed()`, `ieee80211_sched_scan_results()`, and `ieee80211_sched_scan_stopped()` are driver-facing integration points.
- Runtime signals include `WARN_ON()` checks around invalid completion state, scan request presence, missing prepared hardware scan state, and empty IBSS channel sets.
- Useful coverage includes hardware scan success/failure/fallback, single-band and multi-band hardware scans, software scans with associated traffic, no-IR/radar passive scan upgrade, on-channel scan, cancellation before and after driver completion, scheduled scan start/stop/result paths, randomized scan address/probe sequence flags, S1G beacons/channels, and MLO TSF-report link validation.
- Build coverage should include configurations with and without driver `hw_scan`, `sched_scan_start`, `sched_scan_stop`, and `cancel_hw_scan` operations.

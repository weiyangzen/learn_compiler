# Research: sources/linux/net/mac802154/scan.c

## Purpose
`scan.c` implements IEEE 802.15.4 scan, beacon, association, and disassociation management for mac802154.

## Important APIs/Data Structures
- Scan APIs: `mac802154_trigger_scan_locked()`, `mac802154_abort_scan_locked()`, `mac802154_scan_worker()`, and `mac802154_process_beacon()`.
- Beacon APIs: `mac802154_send_beacons_locked()`, `mac802154_stop_beacons_locked()`, and `mac802154_beacon_worker()`.
- Association/disassociation APIs: `mac802154_perform_association()`, `mac802154_process_association_resp()`, `mac802154_process_association_req()`, `mac802154_send_disassociation_notif()`, and `mac802154_process_disassociation_notif()`.
- Uses `cfg802154_scan_request`, `cfg802154_beacon_request`, `ieee802154_*_frame` structs, `wpan_dev` association lists, and `local->ongoing` state bits.

## Control Flow
- Scan start stores an RCU scan request, pauses the MLME TX queue, switches filtering to scan mode, initializes scan page/channel state, notifies nl802154, and queues the worker.
- Scan worker stops the device before channel changes, flushes queued beacons, finds the next valid requested channel, changes channel, restarts filtering, optionally sends a beacon request, computes dwell time, and requeues itself.
- Cleanup clears scan state, cancels work, emits scan-done notification, releases MLME queue hold, restores channel/durations/filtering, and restarts the driver.
- Beaconing stores an RCU beacon request, builds a local beacon frame, and either responds on active scan duration or periodically transmits via MLME TX.
- Association sends command frames, waits on `assoc_done`, records accepted short addresses, and updates coordinator child lists.

## Dependencies
- Uses RTNL, workqueues, cfg802154/nl802154 notifications, driver ops, MLME TX helpers from `tx.c`, and trace event `trace_802154_scan_event()`.
- Depends on `rx.c` to queue received beacons and MAC commands into these processing functions.

## Integration Points
- cfg802154 invokes scan/beacon/association operations through mac802154 interface code.
- RX workers call beacon/association/disassociation processors based on frame type and command ID.
- TX goes through `ieee802154_mlme_tx*()` helpers to serialize management frames with normal TX.

## Risks
- Scan cleanup must handle asynchronous worker completion and user aborts while preserving device/module references.
- Channel changes are intentionally done by bypassing the regular stack; failures abort the scan.
- Association list updates require `association_lock`; duplicate retransmitted association requests are handled but still require careful child cleanup.
- Several paths assume RTNL is held and enforce it with `ASSERT_RTNL()`.

## Test/Build Signals
- Runtime signals are nl802154 scan/beacon notifications, debug logs, and scan trace events.
- No local unit tests; behavior depends on real or simulated IEEE 802.15.4 devices.

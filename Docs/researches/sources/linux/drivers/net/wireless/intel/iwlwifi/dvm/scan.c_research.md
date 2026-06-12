# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/scan.c

## Purpose

This file implements hardware scan control for the DVM iwlwifi driver. It builds and sends firmware scan commands, handles scan notifications, manages scan abort/timeout/completion work, supports normal mac80211 scans, and performs internal short passive scans used as a radio reset mechanism.

## Important APIs and Data Structures

- `iwl_scan_initiate()`: starts a normal or internal scan under `priv->mutex`.
- `iwl_scan_cancel()` and `iwl_scan_cancel_timeout()`: request asynchronous or bounded scan abort.
- `iwl_force_scan_end()`: forcibly clears scan state and completes the mac80211 scan as aborted.
- `iwl_setup_rx_scan_handlers()`: registers scan RX handlers for reply/start/results/complete notifications.
- `iwl_init_scan_params()`: initializes per-band scan TX antenna rotation state.
- `iwl_internal_short_hw_scan()`: queues an internal passive scan used by RF reset.
- `iwl_setup_scan_deferred_work()` / `iwl_cancel_scan_deferred_work()`: initialize and tear down scan-related work items.
- `iwlagn_request_scan()`: allocates/fills `struct iwl_scan_cmd`, adds probe request and channels, updates PAN params, and sends `REPLY_SCAN_CMD`.

Important firmware structures include `struct iwl_scan_cmd`, `struct iwl_scan_channel`, scan notification payloads, and `struct iwl_host_cmd`.

## Control Flow

Normal scan initiation enters through `iwl_scan_initiate()`. It cancels the watchdog, checks RF readiness and scan/abort status bits, records scan type/start time/band, sets `STATUS_SCANNING`, and calls `iwlagn_request_scan()`. On success it queues `scan_check` as a watchdog; on failure it clears scanning state.

`iwlagn_request_scan()` chooses the context from the VIF, allocates a reusable scan command buffer sized for maximum channels and firmware probe length, clears it, configures quiet thresholds, association suspend timing, scan type behavior, TX command fields, band-specific rate/flags, Bluetooth coexistence scan antenna restrictions, RX chain settings, probe request body, filter flags, and channel list. It sets `STATUS_SCAN_HW` before programming PAN parameters, sends the firmware command, and rolls back scan/PAN state on failure.

Channel list creation is split between normal and radio-reset scans. Normal scans iterate `priv->scan_request->channels`, choose active/passive based on requested active scan and `IEEE80211_CHAN_NO_IR`, compute active/passive dwell, and fill default TX power fields. Internal reset scans choose a valid non-busy channel outside the current context channels and use minimal passive dwell.

Firmware scan notifications update state asynchronously. Start/results notifications primarily log details. Complete notification sets `STATUS_SCAN_COMPLETE`, clears `STATUS_SCAN_HW`, queues completion work, and updates Bluetooth status/load if reported by firmware. `iwl_process_scan_complete()` then clears completion/aborting/scanning bits, completes mac80211 scan if appropriate, restarts a pending mac80211 scan after an internal scan, and calls `iwlagn_post_scan()` if firmware remains reachable.

Abort flow queues `abort_scan` work via `iwl_scan_cancel()`. `iwl_do_scan_abort()` sets `STATUS_SCAN_ABORTING` and sends `REPLY_SCAN_ABORT_CMD`; if abort command fails, it forces scan end. `iwl_scan_cancel_timeout()` waits for `STATUS_SCAN_HW` to clear and can process completion inline to avoid racing a follow-up scan.

## Dependencies

This file depends on mac80211 scan request structures, channels, VIFs, and scan completion API; DVM firmware scan command layouts; RXON context state; PAN parameter programming from `rxon.c`; rate/antenna helpers from `rs.h`/`agn.h`; Bluetooth coexistence state; workqueue and delayed work APIs; and global driver status bits.

## Integration Points

- mac80211 scan requests are represented by `priv->scan_request`, `priv->scan_vif`, and `ieee80211_scan_completed()`.
- `rx.c` registers scan notification handlers by calling `iwl_setup_rx_scan_handlers()`.
- `rxon.c` receives `iwlagn_post_scan()` after scan completion and provides `iwlagn_set_pan_params()`.
- `rx.c` and recovery paths call `iwl_internal_short_hw_scan()` through `iwl_force_rf_reset()`.
- Bluetooth coexistence work is queued when scan completion reports BT status changes.

## Risks

- Scan state uses several status bits (`STATUS_SCANNING`, `STATUS_SCAN_HW`, `STATUS_SCAN_ABORTING`, `STATUS_SCAN_COMPLETE`) that must be set and cleared in a race-safe order across firmware notifications and workqueue contexts.
- `iwlagn_request_scan()` depends on `priv->scan_request` for normal scans and must reject too many channels before writing the command buffer.
- Dwell-time limiting depends on active contexts and beacon intervals; incorrect limits can cause missed beacons while associated.
- Internal radio-reset scans share the scan machinery with user scans and can defer or restart normal scans.
- Firmware threshold behavior differs by `new_scan_threshold_behaviour`; the good-CRC threshold workaround is firmware-version sensitive.
- PAN params are temporarily changed during scan and must be restored if command send fails or when scan completes.

## Test and Build Signals

Build signals include valid firmware scan command sizes, notification IDs, and mac80211 scan API usage. Runtime signals include successful active/passive scans on 2.4 and 5 GHz, correct mac80211 completion on normal and aborted scans, watchdog-forced completion when firmware does not respond, internal reset scans while associated, no concurrent scan acceptance, and PAN/BT behavior restoration after scan. Edge tests should include no SSID passive scans, multi-SSID active scans, `no_cck` scans, passive/radar channels, RF-kill during scan, abort races, and scan requests queued during internal scans.

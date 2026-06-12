# Research: sources/linux/drivers/net/wireless/ath/ath9k/htc.h

## Purpose

`htc.h` is the central private header for the ath9k_htc USB driver. It defines firmware-facing command payloads, HTC TX/RX bookkeeping, VIF/STA limits, debug/LED/BTCOEX conditionals, beacon state, private driver state, and cross-file function prototypes.

## Important APIs/Data Structures

- Firmware command structures include TX frame/management/beacon headers, target VIF/STA/aggr/rate/rate-mask structs, target capability, and target stats structs.
- Driver limits include max VIFs, beaconing VIFs, stations, TIDs, RX buffers, TX slots, timeout intervals, and queue thresholds.
- `struct ath9k_htc_vif`, `struct ath9k_htc_sta`, `struct ath9k_htc_rx`, `struct ath9k_htc_tx`, and `struct ath9k_htc_tx_ctl` hold per-interface, per-station, RX, TX, and SKB control metadata.
- Debug structures and stat macros are compiled under `CONFIG_ATH9K_HTC_DEBUGFS`.
- `struct htc_beacon` tracks beacon slots, bmiss count, queue, and slot timing state.
- `struct ath9k_htc_priv` is the main device-private object connecting mac80211, ath_hw, HTC/WMI endpoints, queues, work items, power-save state, BTCOEX, LED state, debugfs, and mutexes.
- Prototypes expose beacon, TX/RX, ANI, power-save, rfkill, LED, probe/disconnect, PM, and debug functions implemented across HTC files.

## Control Flow

The header establishes shared state for the HTC driver. Probe allocates/populates `ath9k_htc_priv`, transport code sends/receives through HTC endpoints, mac80211 operations manipulate VIF/STA/TX/RX state, beacon code uses `htc_beacon`, and optional debug/LED/BTCOEX code compiles to real functions or inline stubs depending on config.

## Dependencies

It includes Linux module/USB/firmware/SKB/netdevice/LED/slab headers, mac80211, and ath9k local headers `common.h`, `htc_hst.h`, `hif_usb.h`, and `wmi.h`. It also depends on cfg80211 interface types, kernel work/timer/tasklet primitives, and common ath9k debug/stat structures.

## Integration Points

Every ath9k_htc implementation file in this group includes `htc.h`. The USB transport uses `HTC_SKB_CB`, debug macros, and endpoint IDs. Beacon, GPIO, debug, TX/RX, init, and main files share `ath9k_htc_priv` and the prototypes here. mac80211 integrates through `ath9k_htc_ops` and ethtool/debug callbacks.

## Risks

This source snapshot has duplicated fields in `struct ath9k_htc_priv` under LED config (`brightness` appears twice), which is a compile risk. Because this header defines packed firmware ABI structures, any layout change can break target firmware communication. `HTC_SKB_CB` depends on fitting into mac80211 driver data and is guarded by `BUILD_BUG_ON`.

## Test/Build Signals

Build should cover debugfs, LED, BTCOEX, and PM config combinations. Strong signals are successful compilation of all HTC files, no packed-struct size regressions, valid ethtool string/stat counts, successful firmware endpoint setup, and stable operation with multiple VIF/STA/beacon configurations.

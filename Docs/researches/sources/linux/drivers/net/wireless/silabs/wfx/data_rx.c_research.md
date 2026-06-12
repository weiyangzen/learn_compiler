# Research: sources/linux/drivers/net/wireless/silabs/wfx/data_rx.c

## Purpose
`data_rx.c` converts firmware RX indications into mac80211 RX SKBs and handles firmware-offloaded Block Ack negotiation notifications.

## Important APIs/Data Structures
The public entry point is `wfx_rx_cb()`. It consumes `struct wfx_hif_ind_rx`, fills `struct ieee80211_rx_status`, inspects 802.11 headers, and calls mac80211 RX APIs. The helper `wfx_rx_handle_ba()` starts or stops offloaded RX BA sessions for BACK action frames on newer firmware.

## Control Flow
HIF RX dispatch strips the HIF header and indication metadata, then calls `wfx_rx_cb()`. The callback validates status and frame length, maps channel/rate/RSSI/encryption fields to mac80211 status, intercepts BACK action frames to inform mac80211 reorder logic, and otherwise submits the SKB via `ieee80211_rx_irqsafe()`.

## Dependencies
It depends on mac80211, `wfx_api_older_than()`, `wvif_to_vif()`, and HIF RX structures.

## Integration Points
This is the final receive handoff from WFX firmware to mac80211, reached through `bh.c` and `hif_rx.c`.

## Risks
Rate-index mapping and RSSI conversion must match firmware encoding. Incorrect BA handling can break aggregation reorder. Malformed SKBs must be dropped before accessing management action fields.

## Test/Build Signals
Signals include RX data delivery, RSSI values in userspace scans/monitoring, encrypted frame handling, AMPDU RX sessions, and no malformed-frame warnings under normal traffic.

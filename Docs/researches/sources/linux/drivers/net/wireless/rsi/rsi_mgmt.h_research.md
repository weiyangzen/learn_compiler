# Research: sources/linux/drivers/net/wireless/rsi/rsi_mgmt.h

## Purpose
`rsi_mgmt.h` is the Redpine/RSI WLAN management protocol contract. It defines host descriptor layouts, command IDs, management/data frame constants, rate encodings, EEPROM offsets, power-save and WoWLAN request formats, scan limits, aggregation settings, radio capability payloads, and the management/core/mac80211 function prototypes used by the RSI driver.

## Important APIs/Data Structures
Key enums include `opmode`, `vap_status`, `peer_type`, `sta_notify_events`, and `cmd_frame_type`. Important packed command structures include `rsi_cmd_desc`, `rsi_boot_params`, `rsi_boot_params_9116`, `rsi_peer_notify`, `rsi_aggr_params`, `rsi_chan_config`, `rsi_vap_caps`, `rsi_set_key`, `rsi_radio_caps`, `rsi_config_vals`, `rsi_request_ps`, `rsi_wowlan_req`, `rsi_bgscan_config`, and `rsi_wlan_9116_features`. Inline helpers decode descriptor queue, length, RSSI, channel, and length/queue fields.

## Control Flow
The header has no executable top-level flow, but it shapes management flow by giving command builders the packed descriptors and command IDs consumed by firmware. RX parsing starts from descriptor words, classifies message types such as card-ready, management RX, TX status, beacon events, sleep notifications, and confirmations, then dispatches through declared functions such as `rsi_mgmt_pkt_recv()` and `rsi_handle_card_ready()`.

## Dependencies
It includes `linux/sort.h`, `rsi_boot_params.h`, and `rsi_main.h`, and its prototypes depend on mac80211 types, SKBs, `rsi_common`, and `rsi_hw`.

## Integration Points
This file connects firmware command construction in management code, TX/RX descriptor parsing in the core path, mac80211 attach/status reporting, key installation, scan/background-scan setup, antenna/radio configuration, power-save, and WoWLAN.

## Risks
Packed firmware ABI structures must retain exact byte order and field sizes. Bit positions for descriptor words, cipher flags, GPIO maps, and queue IDs are easy to misuse. Inline helpers use raw casts to `__le16 *`, so unaligned or malformed buffers can cause subtle platform issues.

## Test/Build Signals
Useful signals are successful RSI driver compilation, sparse/endian warnings on packed structures, mac80211 association and scan tests, key install tests across WEP/TKIP/CCMP, PS/WoWLAN suspend-resume tests, and RX/TX descriptor parsing under firmware-generated traffic.

# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/wlan_cfg.c

## Purpose
This file encodes and decodes WILC firmware configuration frames built from WID identifiers. It serializes set/query WID payloads into the common config frame, stores selected firmware response values in per-device config caches, and dispatches firmware info frames to higher-level event handlers.

## Important APIs/Data Structures
Static template arrays `g_cfg_byte`, `g_cfg_hword`, `g_cfg_word`, and `g_cfg_str` define cached WIDs for status, RSSI, link speed, counters, firmware version, MAC address, and association response. Exported APIs are `wilc_wlan_cfg_set_wid()`, `wilc_wlan_cfg_get_wid()`, `wilc_wlan_cfg_get_val()`, `wilc_wlan_cfg_indicate_rx()`, `wilc_wlan_cfg_init()`, and `wilc_wlan_cfg_deinit()`.

## Control Flow
Set helpers write little-endian WID ID, length, and value into a config frame; binary WIDs append a simple checksum. Query helpers append only WID IDs. RX indication reads the firmware message type, skips the 4-byte response envelope, and routes config replies to `wilc_wlan_parse_response_frame()`, status info to `wilc_wlan_parse_info_frame()` plus `wilc_gnrl_async_info_received()`, network info to `wilc_network_info_received()`, and scan completion to `wilc_scan_complete_received()`.

## Dependencies
The file depends on `wlan_if.h` for WID values and types, `wlan.h` for config frame constants, `wlan_cfg.h` for cache structures, and `netdev.h` for the `struct wilc` layout and event callbacks. It uses Linux unaligned little-endian helpers and `FIELD_GET(WILC_WID_TYPE, wid)`.

## Integration Points
`wlan.c` calls this file while building config transactions and when parsing config RX packets. cfg80211 operation handlers indirectly consume cached values through `wilc_send_config_pkt()` and the WID value copy-out path. Firmware asynchronous network and scan reports enter the host driver through this parser.

## Risks
Frame-size checks return zero bytes written rather than explicit errors, so callers treat malformed or oversized WIDs as timeouts. `wilc_wlan_cfg_set_wid()` casts user buffers directly to `u16 *`/`u32 *`, relying on alignment and host endianness assumptions before lower helpers store little-endian values. String response parsing includes a length prefix in the cached string buffer and silently drops oversized replies.

## Test/Build Signals
Validation should cover SET and GET WIDs for byte, word, string, and binary types, firmware version/MAC/association response retrieval, scan completion and network info events, config timeout behavior, and memory cleanup on partial `wilc_wlan_cfg_init()` allocation failures.

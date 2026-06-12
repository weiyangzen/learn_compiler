# Research: sources/linux/drivers/net/wireless/ti/wl18xx/acx.c

## Purpose
Implements wl18xx-specific ACX configuration commands. These helpers allocate firmware ABI payloads, fill chip-specific fields, and submit them through wlcore command configuration transport.

## Important APIs and Data Structures
- Exports host-interface config, checksum state, statistics clearing, peer HT operation mode, peer capabilities, interrupt notification, RX BA filtering, AP sleep, dynamic firmware traces, and time sync configuration.
- Uses packed payloads from `wl18xx/acx.h`, including `wl18xx_acx_host_config_bitmap`, `wl18xx_acx_checksum_state`, `wlcore_peer_ht_operation_mode`, `wlcore_acx_peer_cap`, and `acx_time_sync_cfg`.
- Reads private wl18xx config from `struct wl18xx_priv` for AP sleep and reads common wlcore state for dynamic traces, SG params, and zone master MAC.

## Control Flow
Each function follows the same pattern: log, allocate a zeroed command object, populate little-endian fields, call `wl1271_cmd_configure` with the appropriate ACX ID, log warnings on firmware/configuration failure, free the object, and return the status.

## Dependencies
- Depends on wlcore command transport (`wl1271_cmd_configure`) and common ACX constants.
- Consumes mac80211 HT capability structures for peer capability programming.
- Uses `wl->conf.sg.params`, `wl->dynamic_fw_traces`, and `wl->zone_master_mac_addr` for firmware features.

## Integration Points
The wl18xx main ops table calls these helpers during hardware init, rate-control updates, peer setup, suspend/resume notification filtering, AP sleep setup, debugfs writes, and time sync configuration. The ACX IDs extend the common wlcore ACX namespace with wl18xx-specific commands.

## Risks
- All payloads are firmware ABI-sensitive; endian conversion and packing must remain exact.
- `wl18xx_acx_set_peer_cap` adds the wlcore-specific HT-operation bit to standard HT caps; missing it would silently disable peer HT handling in firmware.
- Some functions accept booleans stored as u32 or u8 according to firmware layout, so type cleanup can break ABI.
- Runtime allocation failures propagate to caller and may abort hardware init or feature configuration.

## Test/Build Signals
- Build should verify declarations against `acx.h`.
- Runtime signals include `DEBUG_ACX` logs, firmware ACX command return codes, debugfs-triggered trace/stat changes, and successful HT/BA/AP sleep behavior.

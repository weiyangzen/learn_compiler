# Research: sources/linux/drivers/net/wireless/ti/wlcore/cmd.h

## Purpose
`cmd.h` defines the firmware command ABI used by wlcore: command IDs, status codes, timeouts, template identifiers, packed mailbox payload structures, role/link command payloads, key command formats, peer commands, regulatory commands, firmware logger commands, and exported command helper prototypes.

## Important APIs and Data Structures
- Public prototypes cover generic command send/configure/interrogate, role enable/start/stop, device ROC, template building, key installation, peer add/remove, regulatory configuration, firmware logging, and event waiting.
- `enum wl1271_commands` maps host command names to firmware command IDs such as `CMD_INTERROGATE`, `CMD_CONFIGURE`, `CMD_ROLE_START`, `CMD_ADD_PEER`, `CMD_DFS_CHANNEL_CONFIG`, and `CMD_GENERIC_CFG`.
- `struct wl1271_cmd_header` and `struct wl1271_command` define the common mailbox header and maximum parameter payload.
- `struct wl12xx_cmd_role_start` is the central role-start payload, with a union for device, STA/P2P client, IBSS, and AP/P2P GO parameters.
- Security payloads are represented by `struct wl1271_cmd_set_keys`, `enum wl1271_cmd_key_action`, `enum wl1271_cmd_lid_key_type`, and `enum wl1271_cmd_key_type`.
- Template, TIM, PS, ROC/CROC, add/remove-peer, firmware logger, generic config, DFS config, and calibration structs are all `__packed` firmware ABI records.

## Control Flow
The header itself has no executable flow, but it constrains command construction in `cmd.c` and ACX/config callers. Callers fill one of the packed command structs, set command-specific fields, and pass it to `wl1271_cmd_send()` with the matching command ID. Firmware status values returned in `struct wl1271_cmd_header.status` are interpreted by the command send wrappers.

## Dependencies
The file includes `wlcore.h` and forward-declares `struct acx_header`. It uses kernel/mac80211 types and constants made available through wlcore headers, including `ETH_ALEN`, `IEEE80211_MAX_SSID_LEN`, endian typedefs, `MAX_KEY_SIZE`, and nl80211/mac80211-related enums.

## Integration Points
`cmd.c` is the primary consumer. `init.c`, AP/STA setup, scan, key management, event waiting, debugfs firmware logger controls, and chip-specific wl12xx/wl18xx code share these definitions to stay synchronized with firmware ABI expectations.

## Risks
The structures are binary ABI contracts. Reordering fields, changing packing, altering enum values, or modifying maximum sizes can break firmware communication. Several limits are fixed by firmware, including `WL1271_CMD_TEMPL_MAX_SIZE`, `WL1271_CMD_MAX_PARAMS`, `MAX_TLV_LENGTH`, and role/link ID semantics. The misspelled `CMD_STOP_CHANNEL_SWICTH` name must remain ABI-compatible with existing use.

## Test and Build Signals
Build signals include successful compilation of all command callers and absence of struct size/alignment warnings. Runtime validation is indirect: command completion statuses, successful role start/stop, key programming, AP peer add/remove, ROC, firmware logger configuration, and DFS config completion demonstrate that the ABI definitions match firmware expectations.

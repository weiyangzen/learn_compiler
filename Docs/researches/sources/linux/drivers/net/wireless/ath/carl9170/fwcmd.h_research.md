# Research: sources/linux/drivers/net/wireless/ath/carl9170/fwcmd.h

## Purpose

`fwcmd.h` defines the host-to-firmware command ABI and firmware-to-host response/trap formats for CARL9170. It is shared protocol documentation in C form: command IDs, maximum payload sizes, packed command payloads, response payloads, TX status encoding, RF init arguments, power-save state, RX filtering, beacon control, WOL, and key programming.

## Important APIs and data structures

- `CARL9170_MAX_CMD_LEN` and `CARL9170_MAX_CMD_PAYLOAD_LEN` bound all firmware commands.
- `enum carl9170_cmd_oids` assigns command IDs, async variants, and response/trap IDs.
- Key payloads: `struct carl9170_set_key_cmd` and `struct carl9170_disable_key_cmd`.
- Register payloads: `struct carl9170_reg_list`, `struct carl9170_write_reg`, and `struct carl9170_write_reg_byte`.
- RF/PHY payloads: `struct carl9170_rf_init`, `struct carl9170_rf_init_result`, and `CARL9170FW_PHY_HT_*` bit definitions.
- Runtime control payloads: `struct carl9170_psm`, `struct carl9170_rx_filter_cmd`, `struct carl9170_bcn_ctrl_cmd`, and `struct carl9170_wol_cmd`.
- `struct carl9170_cmd_head`, `struct carl9170_cmd`, and `struct carl9170_rsp` are the packed command and response envelopes.
- `_carl9170_tx_status` and associated masks decode compact TX completion entries.

## Control flow

This header has no executable flow. It constrains command builders and response parsers elsewhere. Command paths fill `struct carl9170_cmd` with a `hdr` and one union member, send it through `carl9170_exec_cmd()` or async command paths, and parse matching `struct carl9170_rsp` payloads. The response command byte range differentiates regular responses from traps such as TX completions, PRETBTT, watchdog, text, radar, GPIO, and boot notifications.

## Dependencies

- Uses little-endian integer types and packed/aligned attributes to match firmware byte layout.
- References firmware feature/API constants used by `fw.c`.
- Consumers rely on command size macros matching the packed structure sizes.

## Integration points

- `fw.c` checks firmware API version against `CARL9170FW_API_MIN_VER` and `CARL9170FW_API_MAX_VER`.
- `mac.c` builds key, beacon, TSF, and RX filter commands using these definitions.
- `phy.c` builds `CARL9170_CMD_RF_INIT`, `CARL9170_CMD_FREQ_START`, and HT channel settings.
- `main.c` reads EEPROM and RNG values with `CARL9170_CMD_RREG`, reads TSF, handles WOL/HWRNG paths, and reports TX status.
- USB command transport code uses the envelope and length constants.

## Risks

- This is an ABI. Changing field order, packing, command IDs, or size constants breaks compatibility with firmware.
- `CARL9170_RX_FILTER_*` bits are semantically inverted: a set bit means the matching frame class is discarded. Callers must avoid treating it as a pass mask.
- The compact `_carl9170_tx_status.info` bitfield masks must remain synchronized with firmware-side layout.
- Flexible arrays and zero-length arrays require careful size accounting in command builders to avoid exceeding `CARL9170_MAX_CMD_PAYLOAD_LEN`.

## Test and build signals

- Build-time size assumptions are checked in several command users with `BUILD_BUG_ON()`.
- Runtime command failures should surface as `carl9170_exec_cmd()` errors or malformed responses.
- Good integration signs are successful register reads/writes, key upload/disable, TSF reads, RF init replies, power-save commands, RX filter changes, and correct TX completion parsing.

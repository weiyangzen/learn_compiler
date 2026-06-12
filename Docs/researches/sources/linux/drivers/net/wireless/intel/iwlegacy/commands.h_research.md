# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/commands.h

## Purpose

`commands.h` is the firmware command and notification ABI for the Intel iwlegacy 3945/4965 wireless driver. It assigns numeric command IDs, defines packed little-endian payload layouts, and documents the command/response sequencing used between the host driver and device microcode. The file is not executable logic; it is a contract consumed by command construction, RX notification parsing, station management, scanning, power management, rate scaling, and diagnostics code.

## Important APIs and Data Structures

- Command IDs are defined in the top-level enum: `N_ALIVE`, `N_ERROR`, `C_RXON`, `C_ADD_STA`, `C_TX`, `C_SCAN`, `C_STATS`, `N_RX`, `N_COMPRESSED_BA`, and related IDs. These values drive host command dispatch and RX notification handler tables.
- `struct il_cmd_header` prefixes every command, response, and notification. Its `cmd`, `flags`, and `sequence` fields encode the firmware opcode, failed-command status, queue ID, TFD index, huge-command marker, and unsolicited RX/notification marker.
- Rate and antenna encoding is centralized in `RATE_MCS_*` masks. These fields are reused by RX reports, TX commands, link-quality tables, and 4965 rate scaling.
- RXON structures (`struct il3945_rxon_cmd`, `struct il4965_rxon_cmd`, `struct il_rxon_cmd`, and RXON_ASSOC variants) define channel, BSSID, device type, basic rates, RX chain, HT, filter, and association state programming.
- Station structures (`struct il_addsta_cmd`, 3945/4965 variants, `struct il4965_keyinfo`, `struct sta_id_modify`, add/remove responses) define firmware station-table entries, key material, aggregation controls, sleep TX count, and modification masks.
- TX structures (`struct il3945_tx_cmd`, `struct il_tx_cmd`, `struct il3945_tx_resp`, `struct il4965_tx_resp`, `struct il_compressed_ba_resp`) define MPDU metadata, retry/rate controls, security flags, DMA scratch fields, per-frame status, and block-ack responses.
- Scan structures (`struct il3945_scan_cmd`, `struct il_scan_cmd`, channel entries, SSID IEs, scan notifications) model the hardware scan command with dwell timing, off-channel scheduling, probe request payloads, and completion/status reports.
- Power, Bluetooth, spectrum, statistics, sensitivity, calibration, LED, card-state, and missed-beacon command/notification structs provide the payloads for supporting device features.
- `struct il_rx_pkt` is the common RX envelope. It contains `len_n_flags`, `struct il_cmd_header`, and a union of all expected notification/response payloads plus raw bytes.

## Control Flow

The header describes an implicit control flow rather than implementing one. Driver code builds an `il_cmd_header` plus one of the command payloads, queues it to firmware, and receives a response or notification with the same header format. Sequence macros (`QUEUE_TO_SEQ`, `IDX_TO_SEQ`, `SEQ_TO_QUEUE`, `SEQ_TO_IDX`, `SEQ_HUGE_FRAME`, `SEQ_RX_FRAME`) let command-completion logic match responses to command queue entries.

Operationally, RXON commands configure the radio and clear firmware state, after which station entries and TX power tables must be rebuilt. Station commands populate or modify the firmware station table, then 4965 devices use link-quality commands for retry-rate tables while 3945 devices use rate-scaling commands. TX commands are placed into prioritized host DRAM queues for firmware DMA. Scan commands drive a firmware-managed off-channel scan sequence that reports start, per-channel results, and completion notifications.

## Dependencies

This header includes `<linux/ieee80211.h>` and forward-declares `struct il_priv`. It depends heavily on Linux kernel integer types, endian annotations (`__le16`, `__le32`, `__le64`), packing (`__packed`), `BIT()`, `DECLARE_FLEX_ARRAY`, `__struct_group`, `static_assert`, and `offsetof`. It also embeds mac80211-facing structures such as `struct ieee80211_hdr` and uses nl80211/mac80211 concepts indirectly through command fields and comments.

Most layouts are device-firmware ABI, so consumers must preserve byte order and packing. The file is used by iwlegacy common code and hardware-specific 3945/4965 code to size host commands, parse RX buffers, and fill firmware payloads.

## Integration Points

- `common.c` uses command IDs in `il_get_cmd_string`, send paths (`il_send_cmd*`, `il_enqueue_hcmd`), scan handlers, station add/remove, link-quality commands, power, statistics, Bluetooth, and RX/TX completion code.
- Hardware-specific ops select 3945 versus 4965 command sizes and layouts through functions such as host-command sizing and add-station command building.
- mac80211 integration depends on these layouts for interface configuration, scanning, BSS changes, station lifecycle, TX protection, RX decryption status, and beacon handling.
- Firmware event routing depends on `struct il_rx_pkt` union members matching the notification ID received in `struct il_cmd_header`.
- Regulatory/channel integration uses RXON, scan, TX power, and channel-switch command layouts with EEPROM-derived channel data from the rest of the driver.

## Risks

- ABI drift is the dominant risk. Reordering fields, changing packing, changing flexible-array placement, or using native-endian fields where firmware expects little-endian values can break device communication.
- Some wrapper structures intentionally overlap 3945 and 4965 layouts. Consumers must use the correct size and interpretation for the selected hardware generation.
- RX and TX payloads have variable trailing data. Incorrect length calculations can cause field-spanning writes, truncated commands, DMA overreads, or malformed firmware input.
- RXON commands clear station and TX power state. Callers that issue RXON without rebuilding dependent tables can leave firmware unable to transmit correctly.
- Security and decryption status masks are low-level firmware encodings. Misinterpreting them can mark corrupted frames as decrypted or drop frames that should fall back to software decryption.
- Scan timing constraints are documented in comments but not enforced by the header. Invalid active/passive dwell and max-out timing combinations may trigger firmware errors.

## Test and Build Signals

- Kernel build coverage should catch syntax, packing helper, and static assertion failures. The existing `static_assert` checks around flexible payload offsets in RX/TX structs are important compile-time ABI guards.
- Warnings around field-spanning writes, flexible arrays, and packed structure access are significant because these structs are copied into DMA command buffers.
- Runtime signals include successful firmware alive notifications, successful generic command responses without `IL_CMD_FAILED_MSK`, scan start/results/complete notifications, station add/remove responses, TX completion reports, statistics notifications, and absence of firmware error logs.
- Hardware validation should cover both 3945 and 4965 paths because many command IDs are shared while payload sizes and fields differ.

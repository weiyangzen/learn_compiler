# Research: sources/linux/drivers/net/wireless/ti/wl1251/cmd.h

## Purpose
This header defines the WL1251 firmware command ABI: command ids, command status values, mailbox payload structures, scan/join/template/VBM/PS/key command layouts, and prototypes for command helpers.

## Important APIs/Data Structures
- Function declarations: generic send/configure/interrogate plus VBM, RX/TX path, join, PS mode, packet template, scan, and trigger-scan-timeout helpers.
- `WL1251_COMMAND_TIMEOUT` defines the command-completion wait in milliseconds.
- `enum wl1251_commands` maps host command names to firmware ids.
- `struct wl1251_cmd_header` prefixes all command payloads with id/status.
- Scan structures define global scan parameters and up to `SCAN_MAX_NUM_OF_CHANNELS` channel entries.
- `struct cmd_join` encodes BSSID, beacon/DTIM, RX filter/config, rates, BSS type, channel, SSID, and control flags.
- Template, TIM/VBM, PS params, memory read/write, and key structures define other firmware command payloads.

## Control Flow
Callers allocate one of these command structures, populate payload fields, and pass it to `wl1251_cmd_send()` or one of the helper functions. Firmware returns command status in the shared header, but only selected helpers read the mailbox back and validate it.

## Dependencies
The header includes `wl1251.h` and `net/cfg80211.h`. It forward-declares `struct acx_header` for ACX configure/interrogate integration. It depends on packed layouts and Linux endian types.

## Integration Points
- `cmd.c` implements the declared helpers and uses all command payload layouts.
- `acx.h` embeds `struct wl1251_cmd_header` inside `struct acx_header`.
- Security/key-management code elsewhere uses `struct wl1251_cmd_set_keys`.
- Scan/join/power-save code uses the scan, join, and PS structures.

## Risks
- This header is firmware ABI surface; ids, packing, field sizes, and status values must remain stable.
- `MAX_CMD_PARAMS`, `WL1251_MAX_TEMPLATE_SIZE`, and scan/channel limits need enforcement in callers to avoid buffer overflow or firmware rejection.
- Some enum names and comments are historical/obsolete, so not every command id implies implemented support.

## Test/Build Signals
- Compile checks catch mismatches between helper prototypes and implementations.
- Runtime validation requires firmware command acceptance for scan, join, configure/interrogate, data path, templates, PS mode, VBM, and keys.
- ABI changes should be validated with command mailbox traces or hardware tests.

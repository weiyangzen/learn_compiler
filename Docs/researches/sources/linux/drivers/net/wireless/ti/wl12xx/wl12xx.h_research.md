# Research: sources/linux/drivers/net/wireless/ti/wl12xx/wl12xx.h

## Purpose
Defines wl12xx private constants, chip IDs, firmware version requirements, private driver state, clock identifiers, and firmware status formats for WiLink 6/7 devices.

## Important APIs and Data Structures
- Chip ID constants cover WL127x and WL128x PG revisions.
- Firmware version macros define minimum single-role and multi-role versions for WL127x and WL128x.
- Capacity constants set aggregation buffer size, TX/RX descriptor counts, MAC address count, BA session limit, AP station limit, and link count.
- `struct wl12xx_priv` stores private configuration, reference clock selection, TCXO clock selection, and RX memory pool addresses.
- Clock enums and `struct wl12xx_clock` map board clock choices to hardware indices.
- `struct wl12xx_fw_packet_counters` and `struct wl12xx_fw_status` define the firmware status mailbox format consumed by wlcore status conversion logic.

## Control Flow
This header has no executable code. The lower-driver setup and boot paths use its constants to size wlcore resources, validate firmware versions, identify supported chips, and parse firmware status.

## Dependencies
- Includes `conf.h` for `struct wl12xx_priv_conf`.
- Depends on wlcore definitions such as `WLCORE_FW_VER_IGNORE`, `NUM_TX_QUEUES`, and link/status infrastructure through included users.

## Integration Points
The private state is allocated as the lower-driver extension behind `struct wl1271`. Firmware status structs must match data read from hardware status memory. Version constants are passed into wlcore firmware validation during chip identification.

## Risks
- Firmware status layout is packed and ABI-sensitive; mismatches corrupt interrupt, RX/TX counter, and link power-save interpretation.
- Capacity constants feed descriptor and link accounting; incorrect values can cause out-of-bounds access or underutilization.
- Minimum firmware macros gate compatibility; changing them can allow unsupported firmware or reject working firmware.

## Test/Build Signals
- Build checks occur through wl12xx compilation and users of private structs.
- Runtime signals include chip identification logs, firmware validation results, and correct TX/RX status accounting after boot.

# Research: sources/linux/drivers/net/wireless/ti/wl18xx/wl18xx.h

## Purpose
Defines wl18xx private driver state, firmware version requirements, capacity constants, firmware status layouts, static data extension, and clock configuration structure.

## Important APIs and Data Structures
- Firmware requirement macros require chip version 8, interface type 9, major 0, ignored subtype, and minor 58.
- Capacity constants define command buffer size, aggregation buffer size, TX/RX descriptor count, MAC address count, BA session count, AP station count, and link count.
- `struct wl18xx_priv` stores command buffer, private config, last firmware release index, and extra spare-key count.
- `struct wl18xx_fw_status_priv` holds TX release ring and firmware TX scheduler thresholds.
- `struct wl18xx_fw_status` and `_8_9_1` define firmware status layouts for different firmware API versions.
- `struct wl18xx_static_data_priv` holds PHY firmware version string.
- `struct wl18xx_clk_cfg` and clock enum support PLL programming.

## Control Flow
The header is declarative. `main.c` uses these definitions for allocation sizes, firmware version validation, boot command buffering, status conversion, TX completion, static-data handling, and clock setup.

## Dependencies
- Includes `conf.h` for private config layout.
- Uses wlcore constants such as `WLCORE_FW_VER_IGNORE`, `NUM_TX_QUEUES`, and link capacities through including contexts.

## Integration Points
Private state is allocated by `wlcore_alloc_hw` in `wl18xx_probe`. Firmware status structs are selected after static data reveals firmware API version. TX completion reads `wl18xx_fw_status_priv` through `fw_status->priv`.

## Risks
- Firmware status layouts are packed ABI contracts; selecting the wrong layout corrupts counters and TX completions.
- Command buffer size must be large enough for all wl18xx command payloads and match `wl18xx_trigger_cmd` zero-fill size.
- Capacity constants must remain compatible with wlcore maximums, checked by `BUILD_BUG_ON` in setup.

## Test/Build Signals
- Build checks include setup `BUILD_BUG_ON` capacity checks and users of status fields.
- Runtime validation includes successful firmware version handling, PHY version logging, TX completion ring processing, and stable command submission.

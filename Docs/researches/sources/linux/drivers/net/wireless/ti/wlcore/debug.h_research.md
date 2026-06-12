# Research: sources/linux/drivers/net/wireless/ti/wlcore/debug.h

## Purpose
`debug.h` provides wlcore logging categories and macros. It standardizes the driver prefix, debug bitmask names, error/warning/info helpers, conditional dynamic-debug output, and bounded hex/ascii dumps.

## Important APIs and Data Structures
- `DRIVER_NAME` and `DRIVER_PREFIX` set the log prefix to `wlcore:`.
- Debug categories include `DEBUG_IRQ`, `DEBUG_SPI`, `DEBUG_BOOT`, `DEBUG_MAILBOX`, `DEBUG_EVENT`, `DEBUG_TX`, `DEBUG_RX`, `DEBUG_SCAN`, `DEBUG_CRYPT`, `DEBUG_PSM`, `DEBUG_MAC80211`, `DEBUG_CMD`, `DEBUG_ACX`, `DEBUG_SDIO`, `DEBUG_AP`, `DEBUG_IO`, and aggregate masks.
- `extern u32 wl12xx_debug_level` is the runtime bitmask gate.
- `wl1271_error()`, `wl1271_warning()`, `wl1271_notice()`, and `wl1271_info()` wrap kernel print helpers.
- `wl1271_debug()` routes through `dynamic_pr_debug()` when `CONFIG_DYNAMIC_DEBUG` is enabled, otherwise through `printk(KERN_DEBUG ...)`.
- `wl1271_dump()` and `wl1271_dump_ascii()` cap dumps at `DEBUG_DUMP_LIMIT`.

## Control Flow
The macros check `wl12xx_debug_level` for category-enabled debug and dump output. Error, warning, notice, and info macros always emit at their kernel log levels. Dump helpers use `print_hex_dump_debug()` and truncate to 1024 bytes.

## Dependencies
The header includes Linux `bitops.h` and `printk.h`. It is consumed broadly across wlcore command, IO, init, event, TX/RX, debugfs, ACX, and bus-specific code.

## Integration Points
Every researched implementation file uses these macros for operational diagnostics. Debug categories are used as stable selectors for command tracing, event handling, IO partitioning, boot/init progress, scan and cryptographic command details, and debugfs warnings.

## Risks
Debug masks are global and can expose sensitive material when `DEBUG_CRYPT` dumps key command buffers. Dump limits reduce but do not eliminate leakage risk. Category values are bit positions, so reassigning them can disrupt user-space debug workflows and dynamic debug filtering assumptions.

## Test and Build Signals
Build signals include successful compilation with and without `CONFIG_DYNAMIC_DEBUG`. Runtime signals include expected category-gated debug output under `wl12xx_debug_level`, error/warning lines with the wlcore prefix, and bounded dumps when crypt or IO debugging is enabled.

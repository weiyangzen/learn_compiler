# Research: sources/linux/drivers/net/wireless/ti/wl12xx/acx.h

## Purpose
`acx.h` defines wl12xx-specific ACX event masks, host interface bitmap payload, and firmware statistics layout exposed through debugfs.

## Important APIs/Data Structures
Key macros are `WL12XX_ACX_ALL_EVENTS_VECTOR` and `WL12XX_INTR_MASK`. Important structures include `struct wl1271_acx_host_config_bitmap` and `struct wl12xx_acx_statistics` with nested TX, RX, DMA, ISR, WEP, power, MIC, AES, event, PS, and RX pipe statistics.

## Control Flow
The header has no executable flow. Its structures drive command payload allocation in `acx.c` and typed debugfs field generation in `debugfs.c`.

## Dependencies
It includes `../wlcore/wlcore.h` and `../wlcore/acx.h`, reusing shared wlcore command headers and interrupt definitions.

## Integration Points
`main.c` uses the interrupt masks during boot and setup and sets `wl->stats.fw_stats_len` to `sizeof(struct wl12xx_acx_statistics)`. `debugfs.c` maps individual fields to debugfs entries.

## Risks
Statistics layout is firmware ABI-sensitive; mismatch causes debugfs to read incorrect counters. Interrupt masks define which firmware events reach wlcore, so missing bits can suppress important event processing.

## Test/Build Signals
Build validates field names used by debugfs macros. Runtime validation includes readable fw_stats debugfs files, correct interrupt delivery, and successful host interface bitmap configuration.

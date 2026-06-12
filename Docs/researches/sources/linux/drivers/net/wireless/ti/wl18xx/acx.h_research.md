# Research: sources/linux/drivers/net/wireless/ti/wl18xx/acx.h

## Purpose
Defines wl18xx-specific ACX command IDs, interrupt masks, firmware statistics layouts, feature configuration payloads, and ACX helper prototypes.

## Important APIs and Data Structures
- Extends ACX IDs from `0x0050` through `0x005B` for IPv6 filtering, peer HT operation mode, checksum, statistics clear, peer capabilities, notification filtering, BA filtering, AP sleep, dynamic traces, and time sync.
- `WL18XX_ACX_EVENTS_VECTOR` and `WL18XX_INTR_MASK` define interrupt bits used during boot and runtime masking.
- Statistics structs cover error, TX, RX, ISR, power, filter, rate, aggregation, pipeline, diversity, thermal, calibration, roaming, and DFS counters, aggregated by `struct wl18xx_acx_statistics`.
- Feature payload structs include host interface bitmap, checksum state, peer operation/capabilities, interrupt notify, RX BA filter, AP sleep, dynamic traces, and time sync.
- Declares public ACX helper functions implemented in `acx.c`.

## Control Flow
No executable flow is present. Runtime code fills these structs and sends them through `wl1271_cmd_configure`; debugfs uses the statistics layout to expose firmware counters.

## Dependencies
- Includes wlcore core and common ACX headers.
- Reuses common `struct acx_header`, interrupt bit definitions, `WL12XX_HT_CAP_HT_OPERATION`, and wlcore/mac80211 data types.

## Integration Points
This header is shared by wl18xx ACX implementation, main hardware initialization, TX/RX checksum setup, debugfs firmware statistics generation, and event/interrupt setup. It is a firmware ABI boundary.

## Risks
- Packed structure sizes and field order must match firmware. Debugfs counter offsets also depend on this layout.
- Interrupt masks must stay synchronized with `wl18xx_enable_interrupts` and mailbox event processing.
- Statistics expansion or removal impacts `wl18xx_debugfs_add_files` and `wl->stats.fw_stats_len`.

## Test/Build Signals
- Compile signals include all ACX helper prototypes resolving and debugfs macros finding statistics fields.
- Runtime signals include successful ACX configuration, sane debugfs firmware statistics, and correct interrupt/event delivery.

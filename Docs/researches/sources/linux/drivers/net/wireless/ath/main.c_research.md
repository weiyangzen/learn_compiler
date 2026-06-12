# Research: sources/linux/drivers/net/wireless/ath/main.c

## Purpose
`main.c` provides shared ath module metadata, RX buffer allocation, beacon identity checking, centralized ath logging, and bus type string names.

## Important APIs and Data Structures
Exported symbols are `ath_rxbuf_alloc()`, `ath_is_mybeacon()`, `ath_printk()`, and `ath_bus_type_strings`. It uses `struct ath_common`, `struct sk_buff`, `struct ieee80211_hdr`, `struct va_format`, and wiphy/mac80211 state.

## Control Flow
RX buffer allocation requests extra cacheline padding and reserves bytes until SKB data is aligned to `common->cachelsz`. Beacon checking returns true for beacon frames whose BSSID matches `common->curbssid`. `ath_printk()` formats variable arguments, prefixes logs with device name when available, and emits the `ath_log` tracepoint.

## Dependencies
The file depends on Linux module/export/kernel support, mac80211/cfg80211 types through `ath.h`, and `trace.h` for optional tracepoint logging.

## Integration Points
Ath-family drivers use `ath_rxbuf_alloc()` for DMA/RX buffer setup, `ath_is_mybeacon()` in power-save and beacon tracking, and `ath_printk()` through ath logging macros. `ath_bus_type_strings` standardizes bus names for diagnostics.

## Risks
`ath_rxbuf_alloc()` assumes `common->cachelsz` is initialized and meaningful. Overallocation can happen because allocator size classes may return larger buffers, as noted in comments. `ath_printk()` traces only when common/hw/wiphy are valid, so call sites need to handle early-device logging expectations.

## Test and Build Signals
Build signal is successful shared ath module export. Runtime signals include aligned RX buffers, correct beacon matching for nonzero current BSSID, device-prefixed logs, and tracepoint output when `CONFIG_ATH_TRACEPOINTS` is enabled.

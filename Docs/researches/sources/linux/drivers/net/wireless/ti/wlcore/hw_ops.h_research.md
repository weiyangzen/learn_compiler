# Research: sources/linux/drivers/net/wireless/ti/wlcore/hw_ops.h

## Purpose
`hw_ops.h` is the common inline dispatch layer from wlcore core code to chip-specific hardware operations stored in `wl->ops`. It hides optional versus mandatory callbacks and provides default behavior for unsupported optional features.

## Important APIs and Data Structures
- Mandatory wrappers call `BUG_ON(1)` if missing, including TX block calculation, TX descriptor fields, RX buffer alignment/packet length, firmware status conversion, STA AP rate mask, checksum setup, spare block calculation, key programming, hardware address conversion, and link priority checks.
- Optional wrappers return neutral success or zero when absent, including `prepare_read`, TX completion modes, `init_vif`, firmware identification, RX checksum, AP MIMO/wide-rate mask, debugfs init, static data handling, pre-packet send adjustment, STA rate-control update, interrupt notification, RX BA filter, and AP sleep.
- Feature-specific optional wrappers return `-EINVAL` when unsupported, including smart config, CAC start/stop, and DFS master restart.

## Control Flow
Each inline function checks the corresponding function pointer in `wl->ops`. Mandatory operations fail fast with `BUG_ON()` when absent. Optional operations either call the chip callback or return a default result. Callers can use common names such as `wlcore_hw_init_vif()` without open-coding per-chip checks.

## Dependencies
The header includes `wlcore.h` and `rx.h`. It depends on the definition of `struct wl1271`, the `wl->ops` callback table, TX/RX descriptor types, mac80211 key/STA/HT types, and debugfs `struct dentry`.

## Integration Points
`cmd.c` uses rate-mask wrappers. `init.c` uses AP sleep and VIF init wrappers. `debugfs.c` delegates chip-specific debugfs setup. TX/RX and IO paths rely on descriptor, block, checksum, status conversion, address conversion, and priority wrappers to support wl12xx/wl18xx differences behind common code.

## Risks
Missing mandatory callbacks produce kernel BUGs rather than graceful probe failure, so variant registration must be complete. Optional defaults can hide missing functionality unless callers explicitly treat zero/no-op as unsupported. Feature wrappers returning `-EINVAL` require callers to distinguish unsupported hardware from runtime failure.

## Test and Build Signals
Build coverage checks that all wrapper signatures match the callback table. Runtime validation happens during probe/init, TX/RX traffic, key installation, debugfs setup, and feature operations. Missing mandatory operations will surface quickly as BUGs in exercised paths; optional operations should be validated by feature-specific tests on each chip variant.

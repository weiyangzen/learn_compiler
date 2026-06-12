# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/debugfs.c

## Purpose
This file creates debugfs controls and diagnostics for MT7915-family devices. It exposes firmware logging, system error recovery triggers, MURU and TX statistics, queue inspection, TX power tables, background radar state, RF register access, TWT stats, and per-station fixed-rate controls.

## Important APIs/data structures
- `struct hw_queue_map` maps queue names to PLE/PSE hardware indices.
- Debugfs attributes include `implicit_txbf`, `sys_recovery`, `radar_trigger`, `muru_debug`, firmware debug controls, TX power controls, and RF register access.
- Relay support uses `relay_open()` and `mt7915_debugfs_write_fwlog()` for binary firmware logs.
- `mt7915_init_debugfs()` registers per-PHY debugfs files through `mt76_register_debugfs_fops()`.
- `mt7915_debugfs_rx_fw_monitor()` and `mt7915_debugfs_rx_log()` route firmware monitor/log packets into relay buffers.
- Under `CONFIG_MAC80211_DEBUGFS`, `mt7915_sta_add_debugfs()` adds per-station `fixed_rate` and `hw-queues` files.

## Control flow
Initialization creates a debugfs directory, then adds read-only and read-write files depending on feature availability and whether the PHY is primary or extended. Write handlers parse small user buffers, validate values, and call MCU commands or register writes. Read handlers collect live MCU/register/MIB state under appropriate locking and format it through seq_file or read buffers. Firmware binary logging lazily opens a relay channel, resets it on mode changes, and writes firmware monitor/log packets when RX dispatch identifies them.

## Dependencies
It includes `linux/relay.h`, `mt7915.h`, `eeprom.h`, `mcu.h`, and `mac.h`. It depends on debugfs, seq_file helpers, relayfs, mt76 debugfs registration, MCU command helpers, register accessors, EEPROM capability checks, mac80211 station iteration, and optional `CONFIG_MAC80211_DEBUGFS`.

## Integration points
`init.c` calls `mt7915_init_debugfs()` for the main and optional extended PHY. `mac.c` calls `mt7915_debugfs_rx_fw_monitor()` and `mt7915_debugfs_rx_log()` from RX packet dispatch. Per-station hooks integrate with mac80211 station debugfs callbacks.

## Risks
Several debugfs writes intentionally trigger recovery or firmware crash paths; permissions are `0600`, but misuse can reset hardware. User-buffer parsing is strict and small, so malformed input returns `-EINVAL`. Relay logging uses a static spinlock and shared relay channel; lifetime must stay aligned with debugfs/device teardown. TX power writes can override limits through MCU tables and need careful validation.

## Test/build signals
Build signals include successful compilation with and without `CONFIG_MAC80211_DEBUGFS` and relay support from Kconfig. Runtime signals include expected debugfs files under the PHY directory, readable queue/stat/TX power output, firmware log relay data when enabled, SER commands producing expected recovery behavior, and per-station fixed-rate controls appearing only with mac80211 debugfs.

# Research: sources/linux/drivers/net/wireless/realtek/rtw89/debug.c

## Purpose

`debug.c` provides the rtw89 driver's optional debug message backend and its debugfs control surface. When `CONFIG_RTW89_DEBUGMSG` is enabled it exports the `rtw89_debug_mask` module parameter and the `rtw89_debug()` filtered printer. When `CONFIG_RTW89_DEBUGFS` is enabled it creates a `rtw89` debugfs directory under the wiphy debugfs root with files for register/RF access, TX power tables, MAC memory and debug-port dumps, raw H2C injection, early H2C staging, firmware crash/SER simulation, coexistence information, PHY/station state, DM disable flags, MLO mode forcing, beacon tracking, and firmware-provided MAC diagnostics.

## Important APIs/Data Structures

- `rtw89_debug_mask` is the module-wide bitmask consumed by `rtw89_debug()` and inline helpers from `debug.h`.
- `struct rtw89_debugfs_priv_opt` records whether read/write callbacks need wiphy locking and how large the per-file read buffer should be.
- `struct rtw89_debugfs_priv` binds a debugfs file to an `rtw89_dev`, optional read/write callbacks, callback options, per-file selection state, and a reusable read buffer.
- `struct rtw89_debugfs` groups all per-device debugfs file descriptors. `rtw89_debugfs_templ` is copied into `rtwdev->debugfs` during initialization.
- `file_ops_single_r`, `file_ops_common_rw`, and `file_ops_single_w` share generic debugfs read/write dispatchers and route to the selected callbacks.
- Public debugfs lifecycle APIs are `rtw89_debugfs_init()` and `rtw89_debugfs_deinit()`.
- The file defines many local formatter/parser structures, including `txpwr_ent`, `txpwr_map`, `dbgfs_txpwr_table`, `rtw89_dbg_ser_counters`, and packed `__diag_mac_*` rule/message types for firmware diagnostic elements.

## Control Flow

Debugfs initialization duplicates `rtw89_debugfs_templ`, creates the `rtw89` directory below `rtwdev->hw->wiphy->debugfsdir`, and registers section 0 files for low-level register/RF/MAC dumps plus section 1 files for firmware, coexistence, PHY, station, DM, MLO, beacon, and diagnostic views. Each debugfs file stores a `struct rtw89_debugfs_priv` as private data. Reads allocate or reuse a device-managed buffer, optionally execute inside `wiphy_locked_debugfs_read()`, call the file-specific read callback, record the used length, and serve data through `simple_read_from_buffer()`. Writes allocate a temporary NUL-terminated copy of user data, optionally execute inside `wiphy_locked_debugfs_write()`, and call the file-specific write callback.

Register and RF debugfs files are two-step interfaces: a write selects address/path/mask/length, and a read performs the actual MMIO/RF read. MAC register and MAC memory dumps similarly store selection parameters before producing formatted dumps. TX power dumping leaves power-save mode, prints regulatory/SAR/TAS/antenna-gain context, then walks generation-specific TX power maps. MAC debug-package dumping conditionally combines SS, DLE, DMAC, CMAC, and debug-port dumps; the debug-port path uses large static port-descriptor tables and chip/HCI validation.

Firmware-oriented controls convert hex strings to binary H2C payloads, send raw H2Cs, store or clear early H2Cs, trigger firmware CPU exception or SER L0/L1 simulations, and print SER counters from AX or BE registers. Runtime-status readers format coexistence state, throughput and rate counters, station and VIF CAM mappings, packet offload IDs, disabled DM state, MLO mode state, beacon tracking distributions, and firmware MAC diagnostic rules. The diagnostic path reads the firmware diagnostic element, filters rules by HCI and active band, evaluates equality/increment rules against MMIO or PCI config space, and suppresses negative output when a sequence has a positive rule.

## Dependencies

This file depends on kernel debugfs, module parameters, user-copy helpers, packed firmware data parsing, RCU station access, mac80211 iteration APIs, register polling, and Realtek rtw89 helpers from `coex.h`, `fw.h`, `mac.h`, `pci.h`, `phy.h`, `ps.h`, `reg.h`, `sar.h`, and `util.h`. It also relies on many fields of `struct rtw89_dev`, including `chip`, `hal`, `fw`, `ser`, `btc`, `stats`, `phystat`, `cam_info`, `scan_info`, `pkt_offload`, and MLO/VIF/STA link state.

## Integration Points

The debugfs lifecycle functions are called by the rtw89 core during device bring-up and teardown when debugfs support is compiled in. The exported `rtw89_debug()` and `rtw89_debug_mask` support debug logging throughout the driver when debug-message support is compiled in. Several callbacks call chip-generation hooks or data tables such as `chip->mac_def`, `chip->chip_gen`, `chip->rf_path_num`, SAR/regulatory helpers, firmware H2C helpers, BTC dump functions, and mac80211 station/interface iterators. Debugfs entries directly expose internal driver state to developers and test automation.

## Risks

Most writeable entries operate on live hardware state and can change registers, RF registers, firmware command queues, DM behavior, MLO mode, or intentionally trigger firmware/SER faults. Many read paths leave power-save or light power-save modes before touching hardware, so locking and runtime state assumptions matter. Large formatted dumps depend on fixed buffer sizes; truncation is partially mitigated with trailing ellipsis handling but still affects diagnostics. Input parsers mostly validate argument counts and some bounds, yet malformed or unsafe values can still direct reads/writes to arbitrary device register regions. The diagnostic parser trusts firmware element layout enough to walk packed records with a loop limit, so rule-size validation is critical.

## Test/Build Signals

Build coverage should include both `CONFIG_RTW89_DEBUGFS` and `CONFIG_RTW89_DEBUGMSG` enabled and disabled, because the file is heavily conditional. Useful runtime signals are successful creation/removal of the `rtw89` debugfs directory, sane output from read-only files, expected `-EINVAL`/`-EOPNOTSUPP` responses for invalid selectors or unsupported chip generations, and no lockdep warnings on callbacks marked with `RLOCK`, `WLOCK`, or `RWLOCK`. Hardware validation should exercise at least one AX and one BE chipset because TX power tables, SER counters, crash simulation, and register names differ by generation.

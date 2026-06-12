# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/debugfs.c

## Purpose
This file creates MT7921 debugfs controls and status views for register access, firmware logging, transmit power tables, runtime power management, deep sleep, reset triggering, queue inspection, and SDIO scheduler quotas.

## Important APIs/data structures
The public entry point is `mt7921_init_debugfs(struct mt792x_dev *dev)`. Debugfs attributes include `fops_regval`, `fops_fw_debug`, `fops_pm`, `fops_ds`, `fops_pm_idle_timeout`, and `fops_reset`. `mt7921_txpwr()` formats `struct mt7921_txpwr` into per-rate user/eeprom/TMAC power tables. `mt7921s_sched_quota_read()` exposes SDIO scheduler quota state.

## Control flow
Debugfs initialization registers a base directory with mt76 register fops, then adds queue views, ACQ, TX power, TX stats, firmware debug toggle, runtime PM toggle, idle timeout, chip reset, runtime PM stats, deep-sleep toggle, and an SDIO-only sched-quota file. Setter callbacks acquire the mt792x mutex where hardware or firmware state is touched, update local flags, and send MCU commands as needed.

## Dependencies
The file depends on debugfs helpers, mt76 debugfs registration, mt792x PM helpers, `mt7921_get_txpwr_info()`, `mt7921_mcu_fw_log_2_host()`, `mt7921_set_runtime_pm()`, `mt76_connac_mcu_set_deep_sleep()`, and `mt76_connac_mcu_chip_config()`. SDIO quota reporting depends on `struct mt76_sdio`.

## Integration points
`init.c` calls `mt7921_init_debugfs()` after mac80211 device registration. The controls integrate with firmware log routing, runtime PM scheduling, deep sleep policy, and chip reset/coredump paths. Queue views choose MMIO-specific or generic mt76 readers based on bus type.

## Risks
Debugfs writes can change live hardware state and power policy, so lock coverage and bus checks matter. Runtime PM and deep sleep are unsupported for USB and return `-EOPNOTSUPP`; callers should expect that. The reset knob can trigger coredump or direct WFSYS reset and should be considered a privileged diagnostic path. TX power formatting assumes firmware returns the expected table size.

## Test/build signals
Build coverage comes from `MT7921_COMMON`. Runtime validation should confirm debugfs file creation, register read/write through `debugfs_reg`, firmware log toggling, PM/deep-sleep state changes, chip reset behavior, and SDIO sched-quota visibility only on SDIO devices.

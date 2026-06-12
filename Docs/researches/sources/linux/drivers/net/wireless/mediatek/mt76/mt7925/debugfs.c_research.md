# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/debugfs.c

## Purpose
This file creates MT7925 debugfs controls and diagnostics. It exposes register access, firmware logging, TX power tables, power-save controls, idle timeout, reset trigger, queue stats, runtime PM stats, and deep sleep toggling.

## Important APIs and Data Structures
- `mt7925_reg_get()` and `mt7925_reg_set()` use `mt7925_mcu_regval()` against `dev->mt76.debugfs_reg`.
- `mt7925_fw_debug_get/set()` mirrors `dev->fw_debug` and calls `mt7925_mcu_fw_log_2_host()`.
- `mt7925_txpwr()` queries `mt7925_get_txpwr_info()` and prints CCK/OFDM/HT/VHT/HE/EHT power arrays from `struct mt7925_txpwr`.
- `mt7925_pm_set/get()` controls runtime PM user enable state and schedules power-save work.
- `mt7925_deep_sleep_set/get()` controls user deep-sleep state and calls `mt7925_mcu_set_deep_sleep()`.
- `mt7925_chip_reset()` either calls `mt792x_reset()` or asks firmware to assert through `mt7925_mcu_chip_config("assert")`.
- `mt7925_init_debugfs()` registers the files.

## Control Flow
Debugfs operations acquire the mt792x mutex around firmware/register side effects. Runtime PM writes force the chip awake before changing policy and rescheduling power save. Deep sleep writes are blocked on USB and suppressed while monitor mode is active. Chip reset writes distinguish direct wifisys reset (`1`) from firmware assert/coredump collection.

## Dependencies
The file depends on debugfs, seq_file, mt76 debugfs registration, MT7925 MCU helpers, shared mt792x PM helpers, and bus-type checks such as `mt76_is_usb()` and `mt76_is_mmio()`.

## Integration Points
`mt7925_init_work()` calls `mt7925_init_debugfs()` after mac80211 device registration. Debugfs operations call into `mcu.c` for firmware interaction and into shared mt792x queue/PM readers for diagnostics.

## Risks
- Register and firmware-log access can time out or fail if the chip is asleep or asserting; mutex coverage reduces but does not eliminate that risk.
- Power and deep-sleep controls are runtime policy knobs and can interfere with normal PM testing.
- `txpower_sku` allocates a full `struct mt7925_txpwr` and depends on firmware response layout matching `mcu.h`.
- Reset trigger semantics differ by written value, which can surprise manual users.

## Test and Build Signals
Build signals include debugfs and MT7925 common compilation. Runtime validation includes presence of expected debugfs files, successful register read/write through `regidx/regval`, correct TX power table output, PM toggles reflected in PM stats, and reset/coredump paths behaving as documented.

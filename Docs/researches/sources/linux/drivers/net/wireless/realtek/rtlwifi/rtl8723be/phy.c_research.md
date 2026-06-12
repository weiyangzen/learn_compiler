# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/phy.c

## Purpose
`phy.c` implements RTL8723BE PHY and RF control: RF register access, table-driven MAC/BB/RF configuration, TX power-by-rate parsing and programming, bandwidth/channel switching, scan-time DM pause/resume, IQK/LCK calibration, antenna path switching, and RF power-state transitions.

## Important APIs/data structures
- Public APIs include RF read/write, MAC/BB/RF config, original-value capture, TX power level setting, scan backup, bandwidth mode, channel switch, IQK/LCK calibration, RF path switch, RF header configuration, IO command handling, and RF power-state setting.
- Table-driven configuration uses arrays from `table.h` (`RTL8723BEMAC_1T_ARRAY`, `RTL8723BEPHY_REG_1TARRAY`, `RTL8723BEAGCTAB_1TARRAY`, `RTL8723BEPHY_REG_ARRAY_PG`, `RTL8723BE_RADIOA_1TARRAY`) and condition evaluation in `_rtl8723be_check_positive`.
- TX power state is stored in `rtlphy->tx_power_by_rate_offset`, `txpwr_by_rate_base_24g`, EFUSE-derived per-channel power arrays, and IQK matrix backups.
- Calibration helpers manipulate ADDA, MAC, BB, IQK, and RF registers and preserve backup arrays in `rtlphy`.

## Control flow
Initialization calls configure MAC from a table, enables BB/RF hardware blocks, applies BB/AGC/TX-power tables, configures RF through RF6052 helpers, and applies crystal-cap settings. The generic table loader walks pairs of values, honors conditional markers, and calls a supplied register writer.

Channel switching builds pre/RF/post command arrays, sets TX power for the target channel, writes `RF_CHNLBW`, and advances stage/step state. Bandwidth switching updates MAC BW mode, RRSR sideband, BB RF mode registers, CCK/OFDM sideband registers, and RF6052 bandwidth.

IQK runs up to three calibration trials, compares similarity among results, fills path A/B IQK matrices, saves the selected matrix by channel index, and restores saved register state. LCK waits for scanning to finish, pauses TX or RF modes as needed, performs RF LC calibration, and restores state. RF power changes drain TX queues, call NIC enable/disable for halt-level IPS, program RF on/sleep registers, and update LEDs through hardware ops.

## Dependencies
The file depends on rtlwifi core, PCI and power-save helpers, local `reg.h`, `def.h`, `phy.h`, `rf.h`, `dm.h`, `table.h`, `trx.h`, shared RTL8723 PHY/DM helpers, Linux delay/spinlock primitives, and mac80211 channel/link state. It uses RF6052 routines declared in `rf.h` and shared calibration helpers such as `rtl8723_phy_rf_serial_read`, `rtl8723_phy_path_adda_on`, and IQK matrix fill for path A.

## Integration points
`hw.c` calls MAC/BB/RF config, calibration, RF path switching, RF power operations, and TX power tracking during bring-up and power transitions. `dm.c` calls TX power level, IQK, and LCK during thermal tracking. `set_hw_reg(HW_VAR_IO_CMD)` routes scan pause/resume into `rtl8723be_phy_set_io_cmd`. Descriptor/rate definitions from `def.h` are used to map rates to TX power registers.

## Risks
Register sequences are timing-sensitive and include many magic constants and delays. Conditional table parsing must match table encoding exactly or board/package-specific settings will be skipped or misapplied. Several routines include path-B logic although RTL8723BE is set to RF_1T1R in chip detection; accidental 2T assumptions could touch invalid paths. RF power-off waits for TX queues with bounded polling, so busy queues can force partial sleep/off transitions.

## Test/build signals
Build success requires table arrays, RF6052 helpers, and shared RTL8723 PHY helpers. Runtime signals include successful BB/RF config during init, valid TX power programming from EFUSE, stable channel and bandwidth changes, successful association on channels 1-14, IQK/LCK completion logs, no RF-lock deadlocks, and correct RF on/off behavior under IPS/LPS and scan transitions.

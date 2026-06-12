# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723com/phy_common.c

## Purpose
This file implements shared RTL8723AE/RTL8723BE PHY and RF helper routines. It provides BB register access, RF serial access, TX power index conversion, BB/RF register-definition initialization, software channel command construction, IQK matrix programming, ADDA/MAC register save/restore, calibration MAC setup, path standby, and PI mode switching.

## Important APIs/Data Structures
- BB access: `rtl8723_phy_query_bb_reg` and `rtl8723_phy_set_bb_reg`.
- RF 3-wire access: `rtl8723_phy_rf_serial_read` and `rtl8723_phy_rf_serial_write`.
- Calibration helpers: `rtl8723_phy_path_a_fill_iqk_matrix`, `rtl8723_save_adda_registers`, `rtl8723_phy_save_mac_registers`, reload counterparts, `rtl8723_phy_path_adda_on`, `rtl8723_phy_mac_setting_calibration`, `rtl8723_phy_path_a_standby`, and `rtl8723_phy_pi_mode_switch`.
- `rtl8723_phy_init_bb_rf_reg_def` fills `rtlphy->phyreg_def[]` with path-specific BB/RF register addresses.
- `rtl8723_phy_set_sw_chnl_cmdarray` appends one `struct swchnlcmd` entry.

## Control Flow
Register query reads a dword, masks, shifts, and returns the field. Register set optionally read-modify-writes under a bitmask. RF serial read programs LSSI read address/edge, delays, selects PI or SI readback register, and returns RF data. RF serial write packs offset and 20-bit data into the RF 3-wire write register. Calibration helpers save current register state, write calibration modes, derive IQ imbalance correction values from selected candidates, and restore saved registers after calibration. The channel command helper validates table pointer and bounds before filling one command slot.

## Dependencies
- Includes `../wifi.h`, `phy_common.h`, and `../rtl8723ae/reg.h`.
- Uses common rtlwifi helpers such as `rtl_read_dword`, `rtl_write_dword`, `rtl_get_bbreg`, `rtl_set_bbreg`, `calculate_bit_shift`, and `rtl_hal`.
- Depends on many PHY register constants and calibration sizes such as `IQK_MAC_REG_NUM` and `IQK_ADDA_REG_NUM`.

## Integration Points
- Chip-specific RTL8723BE PHY/RF code calls these helpers for low-level BB/RF access and calibration.
- `sw.c` maps generic HAL BB register callbacks to `rtl8723_phy_query_bb_reg` and `rtl8723_phy_set_bb_reg`.
- RF setup in `rtl8723be/rf.c` relies on `rtlphy->phyreg_def[]` being initialized correctly.

## Risks
- `RT_CANNOT_IO(hw)` is defined false in the header, so IO guard branches do not currently protect real access.
- RF read/write timing and edge programming are hardware-sensitive.
- Calibration routines rely on signed fixed-point transformations and bit slicing; wrong masks produce poor IQ correction.
- Shared use of `rtl8723ae/reg.h` constants for RTL8723BE common code can create hidden coupling.

## Test/Build Signals
- Build signal: exported symbols resolve for RTL8723AE/BE modules and all PHY constants compile.
- Runtime signal: BB/RF register debug logs show expected values, RF table programming succeeds, channel changes work, and IQK calibration completes without corrupting MAC/ADDA state.
- Wireless signal: normal sensitivity, EVM/RSSI behavior, and stable throughput after calibration/channel switching.

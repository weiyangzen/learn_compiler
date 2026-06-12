# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/phy.c

## Purpose

`phy.c` is the RTL8821AE/RTL8812AE physical-layer implementation for the Realtek `rtlwifi` PCI wireless driver. It programs MAC/BB/RF initialization tables, abstracts direct BB and serial RF register access, switches bands/channels/bandwidths, derives transmit-power indexes from efuse/table data and regulatory limits, performs RTL8821A IQ calibration, and coordinates RF power-state transitions used by power saving.

The file is hardware-control code: most functions translate driver state in `rtl_priv`, `rtl_hal`, `rtl_phy`, `rtl_efuse`, `rtl_dm`, `rtl_ps_ctl`, and PCI TX rings into register reads/writes through `rtl_read_*`, `rtl_write_*`, `rtl_set_bbreg`, and `rtl_set_rfreg`.

## Important APIs and Data Structures

- Public BB/RF accessors: `rtl8821ae_phy_query_bb_reg`, `rtl8821ae_phy_set_bb_reg`, `rtl8821ae_phy_query_rf_reg`, and `rtl8821ae_phy_set_rf_reg`. BB access is direct dword masked IO; RF access is serialized behind `rtlpriv->locks.rf_lock` and delegated to `_rtl8821ae_phy_rf_serial_read/write`.
- Initialization entry points: `rtl8821ae_phy_mac_config`, `rtl8821ae_phy_bb_config`, `rtl8821ae_phy_rf_config`, `rtl8812ae_phy_config_rf_with_headerfile`, and `rtl8821ae_phy_config_rf_with_headerfile`.
- Band/channel/bandwidth APIs: `rtl8821ae_phy_switch_wirelessband`, `rtl8821ae_phy_set_bw_mode`, `rtl8821ae_phy_set_bw_mode_callback`, `rtl8821ae_phy_sw_chnl`, and `rtl8821ae_phy_sw_chnl_callback`.
- Transmit-power APIs: `rtl8821ae_phy_get_txpower_level`, `rtl8821ae_phy_set_txpower_level`, and `rtl8821ae_phy_set_txpower_level_by_path`, with many static helpers for power-by-rate, power-limit parsing, efuse offsets, and register writes.
- Calibration APIs: `rtl8821ae_phy_iq_calibrate`, `rtl8821ae_do_iqk`, `rtl8821ae_reset_iqk_result`, and stubs for `rtl8812ae_phy_iq_calibrate` and `rtl8821ae_phy_lc_calibrate`.
- RF power APIs: `rtl8821ae_phy_set_rf_power_state`, `_rtl8821ae_phy_set_rf_power_state`, and `rtl8821ae_phy_set_rf_on`.
- Key data structures are external driver structures accessed through helpers: `struct ieee80211_hw`, `struct rtl_priv`, `struct rtl_hal`, `struct rtl_phy`, `struct rtl_efuse`, `struct rtl_dm`, `struct rtl_mac`, `struct rtl_ps_ctl`, `struct rtl_pci_priv`, `struct rtl8192_tx_ring`, and `struct bb_reg_def`.
- Static register-table parser `__rtl8821ae_phy_config_with_headerfile` interprets generated arrays from `table.h` as `(addr, value)` pairs with positive/else/endif conditional markers in high bits.

## Control Flow

Driver initialization calls `rtl8821ae_phy_mac_config`, `rtl8821ae_phy_bb_config`, and `rtl8821ae_phy_rf_config`. MAC config selects the 8821AE or 8812AE generated MAC table and feeds it to the shared header-file parser. BB config initializes RF register definitions, enables BB/PCIe functions, toggles RF control registers, runs `_rtl8821ae_phy_bb8821a_config_parafile`, programs crystal capacitance from efuse, and caches register `0x837`.

`_rtl8821ae_phy_bb8821a_config_parafile` is the main BB initialization sequence. It resets transmit-power limit tables to `MAX_POWER_INDEX`, loads regulatory power limits unless efuse regulatory mode disables them, applies PHY register tables, initializes and loads power-by-rate PG tables when autoload succeeded, converts power-by-rate dBm values to relative offsets, converts power limits to power-index offsets, applies AGC tables, and records CCK high-power state.

Table parsing is centralized. `__rtl8821ae_phy_config_with_headerfile` walks generated `u32` pairs, evaluates condition records through `_rtl8821ae_check_positive`, tracks `matched/skipped` state for if/else/endif blocks, and invokes a supplied setter for ordinary pairs. MAC tables use `rtl_write_byte_with_val32`, BB PHY tables use `_rtl8821ae_config_bb_reg`, AGC tables use `rtl_set_bbreg_with_dwmask`, and RF tables use path-specific wrappers.

RF serial read/write masks the RF offset to 8 bits. Reads optionally toggle CCA around the operation for non-8821AE/non-8812A-C-cut hardware, program `RHSSIREAD_8821AE`, wait on newer hardware, then read PI or SI readback registers based on current path mode. Writes pack `(offset << 20) | data` into the path's `rf3wire_offset`.

Band switching updates `rtlhal->current_bandtype`, configures OFDM/CCK paths, RFE pinmux/inversion for 8812A board variants, CCK check behavior, TX swing registers, and power-tracking state. Bandwidth switching writes MAC protocol bandwidth bits, secondary-channel mapping, RF mode registers, ADC buffer clock, CCK sideband bits, spur workarounds, and RF6052 bandwidth.

Channel switching waits for LCK to finish, changes band if the target channel crosses 2.4G/5G, programs `RFC_AREA` and RF `RF_CHNLBW` per path, applies 5G APK settings for 8821AE, clears power-tracking state, and refreshes per-rate TX power for the new channel.

Transmit power is computed by combining efuse base values, bandwidth/path/rate diffs, PG power-by-rate offsets, regulatory power limits, and dynamic management remnants. `_rtl8821ae_get_txpower_index` selects the correct efuse table for 2.4G, 5G, 20/40/80 MHz, CCK/OFDM/HT/VHT, adds or subtracts power-by-rate differences for high VHT MCS cases, clamps to `MAX_POWER_INDEX`, and `_rtl8821ae_phy_set_txpower_index` writes the value into the rate-specific TXAGC register byte.

IQ calibration for RTL8821AE backs up MAC/BB, AFE, and RF registers, disables normal MAC receive/CCA behavior, repeatedly performs LOK/TXK/RXK steps with one-shot calibration triggers, optionally handles VDF for 80 MHz, averages compatible results, fills IQC registers, and restores RF/AFE/MACBB state. The public wrapper guards this with `rtlpriv->locks.iqk_lock` and the `rtlphy->lck_inprogress` flag.

RF power state changes distinguish `ERFON` and `ERFOFF`. `ERFON` may re-enable a halted NIC through `rtl_ps_enable_nic`, otherwise it directly powers RF/MAC registers and updates LEDs by link state. `ERFOFF` waits for non-beacon PCI TX queues to drain up to `MAX_DOZE_WAITING_TIMES_9x`, optionally disables the NIC for IPS halt, and updates LEDs according to the off reason.

## Dependencies

- Local headers: `reg.h`, `def.h`, `phy.h`, `rf.h`, `dm.h`, `table.h`, `trx.h`, `hw.h`.
- Shared rtlwifi headers: `../wifi.h`, `../pci.h`, `../ps.h`, `../efuse.h`, and Bluetooth coexistence `../btcoexist/halbt_precomp.h`.
- Generated table symbols from `table.h`: MAC, PHY, AGC, RF, PG, and TX power limit arrays for RTL8821AE and RTL8812AE.
- Register constants and bit masks from `reg.h` are pervasive, especially `REG_*`, `R*` BB register addresses, `MASK*`, `BMASK*`, and RF masks.
- External helpers/macros include `rtl_priv`, `rtl_hal`, `rtl_efuse`, `rtl_mac`, `rtl_psc`, `rtl_pcipriv`, `rtl_read_*`, `rtl_write_*`, `rtl_set_bbreg`, `rtl_get_bbreg`, `rtl_set_rfreg`, `rtl_get_rfreg`, `calculate_bit_shift`, `rtl_ps_enable_nic`, `rtl_ps_disable_nic`, LED ops, and DM routines.

## Integration Points

- The file implements prototypes declared in `phy.h` and is called by higher-level hardware bring-up, channel configuration, scanning, dynamic management, and power-save paths.
- `rf.c` integrates via `rtl8821ae_phy_rf6052_config` and `rtl8821ae_phy_rf6052_set_bandwidth`.
- `dm.c` integration appears through transmit-power tracking reset, DIG/CCK CCA write helpers, and IQK thermal tracking callers.
- `hw.c`/driver ops integration occurs through `set_hw_reg`, LED control callbacks, beacon stop/resume helpers, and NIC enable/disable power-save routines.
- The generated table arrays are a contract: their condition markers, lengths, and tuple widths must match the parsers in this file.

## Risks

- Register programming is order-sensitive and includes many undocumented magic values. Reordering initialization, calibration, or band-switch sequences can break RF bring-up or regulatory power behavior.
- Several conditionals are hardware-version, cut, RFE type, BT coexistence, and interface dependent; incorrect identification in `rtlhal` can program the wrong pinmux, RF path, or power sequence.
- The power-limit code has dense multidimensional indexing. It contains a suspicious 5G non-worldwide access using `[regu][chnl][sec][chnl][rf_path]` rather than the apparent bandwidth index, which is worth review if this code is changed.
- Calibration loops use bitwise negation checks such as `if (~iqk_ready)` and `if (~tx_fail)`, which are non-obvious for boolean bit results and may not mean logical false in every helper return convention.
- `rtl8812ae_phy_iq_calibrate` and `rtl8821ae_phy_lc_calibrate` are empty stubs, so callers may assume calibration coverage that is not present for those paths.
- Long busy waits and `mdelay` calls run in hardware paths; changes must preserve execution context constraints and avoid sleeping in atomic contexts.

## Test/Build Signals

- Build coverage should compile the RTL8821AE driver with this file and generated `table.h` symbols present; missing array lengths or prototypes will fail at compile/link time.
- Useful runtime signals are successful MAC/BB/RF init logs, channel switch without warnings, correct 2.4G/5G association, no repeated `"Invalid Rate"`, `"Wrong index"`, or `"switch case ... not processed"` messages, and no RF power transition stalls on busy TX rings.
- Hardware validation should exercise 2.4G and 5G, 20/40/80 MHz bandwidths, scan pause/resume, IPS RF off/on, and thermal/IQK-triggered calibration on RTL8821AE and RTL8812AE variants.
- Regulatory validation should compare TX power register programming against efuse and table expectations for FCC/MKK/ETSI/WW13 power-limit rows.

# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9462_2p0_initvals.h

## Purpose

`ar9462_2p0_initvals.h` provides the complete AR9462 2.0 initialization table set for ath9k. It defines mode-specific fast-clock, baseband, radio, SOC, MAC, TX gain, RX gain, mixed RX gain, XLNA-related overrides, and PCIe PHY clock-request programming used by the AR9003 hardware initialization path.

## Important APIs/Data Structures

- Header guard: `INITVALS_9462_2P0_H`.
- Aliases:
  - `ar9462_2p0_mac_postamble` reuses `ar9331_1p1_mac_postamble`.
  - `ar9462_2p0_common_wo_xlna_rx_gain` reuses `ar9300Common_wo_xlna_rx_gain_table_2p2`.
  - `ar9462_2p0_common_5g_xlna_only_rxgain` maps to `ar9462_2p0_common_mixed_rx_gain`.
  - `ar9462_2p0_baseband_core_txfir_coeff_japan_2484` reuses the AR9300 2.2 Japan FIR table.
- Main arrays:
  - `ar9462_2p0_mac_core[][2]`, `ar9462_2p0_baseband_core[][2]`, `ar9462_2p0_radio_core[][2]`, and `ar9462_2p0_soc_preamble[][2]`.
  - `ar9462_2p0_baseband_postamble[][5]`, `ar9462_2p0_radio_postamble[][5]`, `ar9462_2p0_radio_postamble_sys2ant[][5]`, and `ar9462_2p0_soc_postamble[][5]`.
  - `ar9462_2p0_modes_fast_clock[][3]` with columns for 5G HT20 and 5G HT40.
  - TX gain arrays `ar9462_2p0_modes_low_ob_db_tx_gain`, `ar9462_2p0_modes_mix_ob_db_tx_gain`, and `ar9462_2p0_modes_high_ob_db_tx_gain`.
  - RX gain arrays `ar9462_2p0_common_rx_gain` and `ar9462_2p0_common_mixed_rx_gain`, plus small baseband/XLNA override arrays.
  - `ar9462_2p0_pciephy_clkreq_disable_L1[][2]` for PCIe low-power/clock-request configuration.

## Control Flow

The header is pure data. AR9462 2.0 setup code assigns these arrays into hardware init descriptors. PHY initialization writes core and postamble arrays in split phases, writes RX gain and TX gain arrays according to configured antenna/gain policy, applies fast-clock rows for 5 GHz fast-clock modes, and may apply PCIe PHY arrays depending on bus power-management configuration. The 2.0 file also acts as a base layer for AR9462 2.1 through macro aliases in the 2.1 header.

## Dependencies

- Requires `u32` and the ath9k init-array macros/types.
- Depends on AR9331 1.1 and AR9300 2.2 symbols for aliased MAC postamble, no-XLNA RX gain, and Japan FIR data.
- Depends on AR9003/AR9462 initialization code selecting the correct gain variant and optional PCIe arrays.
- Used by later revision headers as a dependency source for reused 2.1 symbols.

## Integration Points

- Core/postamble arrays populate `iniMac`, `iniBB`, `iniRadio`, `iniSOC`, and `ini_radio_post_sys2ant`.
- RX gain arrays populate `iniModesRxGain` and AR9462-specific mixed/XLNA gain descriptors.
- TX gain arrays populate `iniModesTxGain` based on OB/DB policy.
- Fast-clock data populates `iniModesFastClock`.
- PCIe PHY data populates PCIe SerDes descriptors when clock-request/L1 behavior requires it.
- Japan 2484 MHz FIR alias integrates with channel-specific CCK FIR programming.

## Risks

- This is a dense base table for both AR9462 2.0 and later 2.1 reuse; local edits can affect multiple chip revisions.
- RX gain policy is split across common, mixed, no-XLNA, and XLNA-only paths. Selecting the wrong table can produce poor sensitivity or calibration issues.
- The `[3]` fast-clock table has a different width from the usual `[5]` mode tables; treating it as a four-mode table would be incorrect.
- PCIe PHY values affect power management and link stability; they need platform testing, not just compilation.

## Test/Build Signals

- Build signal: all arrays compile as `static const u32` initializers and all alias targets resolve.
- Static signal: table widths remain `[2]`, `[3]`, or `[5]` as expected by the consumer descriptors.
- Runtime signal: AR9462 2.0 devices should reset, calibrate, associate, handle 2.4/5 GHz channel changes, apply fast-clock on 5 GHz HT modes, and maintain PCIe stability across suspend/resume or L1 transitions when those arrays are used.

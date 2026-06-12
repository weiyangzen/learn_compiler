# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9565_1p0_initvals.h

## Purpose
This header defines AR9565 1.0 ath9k hardware initialization values. It supplies the register programming tables for MAC, baseband, radio, SoC, PCIe PHY, fast clock, RX gain, and multiple TX gain profiles for this single-chip wireless device.

## Important APIs/data structures
- Header guard: `INITVALS_9565_1P0_H`.
- Alias macros reuse `ar9331_1p1_mac_postamble`, map `ar9565_1p0_Modes_lowest_ob_db_tx_gain_table` to the low-OB/DB table, and reuse the AR9300 2.2 Japan 2484 MHz TX FIR table.
- Main arrays include `ar9565_1p0_mac_core`, `ar9565_1p0_baseband_core`, `ar9565_1p0_baseband_postamble`, `ar9565_1p0_radio_core`, `ar9565_1p0_radio_postamble`, `ar9565_1p0_soc_preamble`, `ar9565_1p0_soc_postamble`, `ar9565_1p0_Common_rx_gain_table`, `ar9565_1p0_pciephy_clkreq_disable_L1`, `ar9565_1p0_modes_fast_clock`, `ar9565_1p0_common_wo_xlna_rx_gain_table`, and low/high/high-power TX gain tables.
- Two-column arrays carry all-mode register writes, three-column arrays carry mode-specific clock/PHY settings, and five-column arrays carry band/channel-width settings.

## Control flow
There is no local executable logic. ath9k hardware setup selects these tables for AR9565 1.0, writes core tables during reset/attach, applies postamble rows for the active wireless mode, and chooses gain/PCIe/fast-clock tables according to board and power-management configuration.

## Dependencies
- Requires `u32`.
- Depends on shared initval symbols such as `ar9331_1p1_mac_postamble` and `ar9300_2p2_baseband_core_txfir_coeff_japan_2484`.
- AR9565 1.1 aliases most of this file's symbols, so these 1.0 definitions are also the base data for later AR9565 revision support.

## Integration points
- Integrated into ath9k AR9565 reset and channel setup paths.
- The `ar9565_1p0_pciephy_clkreq_disable_L1` table connects hardware init with PCIe low-power state handling.
- Gain tables are selected by transmit-power strategy and board-specific antenna/power capabilities.

## Risks
- AR9565 1.1 inherits most 1.0 tables, so any 1.0 table edit can affect both revisions.
- Power-management rows for PCIe PHY/L1 handling are sensitive; incorrect values can cause resume, link, or device-discovery failures.
- RX/TX gain tables affect RF performance and may fail only under specific channels, power levels, or antenna configurations.

## Test/build signals
- Build signal: ath9k compiles with AR9565 1.0 and 1.1 aliases resolved.
- Runtime signal: AR9565 1.0 devices probe, survive reset/suspend/resume, and transmit/receive reliably under HT20/HT40 channel modes.
- Targeted validation should cover PCIe L1 clock-request behavior, fast-clock table application, and low/high/high-power TX gain selections.

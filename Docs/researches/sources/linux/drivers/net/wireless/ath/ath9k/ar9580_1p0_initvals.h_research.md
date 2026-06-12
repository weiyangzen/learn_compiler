# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9580_1p0_initvals.h

## Purpose
This header contains AR9580 1.0 ath9k hardware initialization tables. It provides chip-specific radio, baseband, MAC, RX gain, TX gain, DFS postamble, and mode-specific postamble values used by the AR9003-family initialization path.

## Important APIs/data structures
- Header guard: `INITVALS_9580_1P0_H`.
- Alias macros reuse `ar9300_2p2_soc_preamble`, `ar9300_2p2_soc_postamble`, `ar9300_2p2_mac_postamble`, AR9300 no-XLNA RX gain data, several AR9300 TX gain tables, AR9300 fast-clock settings, and AR9300 Japan 2484 MHz TX FIR coefficients.
- Local arrays include `ar9580_1p0_radio_core`, `ar9580_1p0_radio_postamble`, `ar9580_1p0_baseband_core`, `ar9580_1p0_low_ob_db_tx_gain_table`, `ar9580_1p0_high_power_tx_gain_table`, `ar9580_1p0_lowest_ob_db_tx_gain_table`, `ar9580_1p0_mac_core`, `ar9580_1p0_mixed_ob_db_tx_gain_table`, `ar9580_1p0_type6_tx_gain_table`, `ar9580_1p0_rx_gain_table`, `ar9580_1p0_baseband_postamble`, and `ar9580_1p0_baseband_postamble_dfs_channel`.
- Uses two-column all-mode arrays, five-column band/channel-width arrays, and a three-column DFS-channel postamble table.

## Control flow
The header has no functions. ath9k selects AR9580 1.0 tables during device setup, iterates all-mode core tables, applies mode-specific postambles for active channel characteristics, and chooses TX/RX gain tables according to board and power configuration.

## Dependencies
- Requires `u32`.
- Depends on shared `ar9300_2p2_*` symbols for SoC, MAC postamble, no-XLNA RX gain, some TX gain profiles, fast clock, and Japan-channel coefficients.
- The DFS-channel table depends on consumer logic that applies additional postamble rows for DFS operation.

## Integration points
- Integrates AR9580 1.0 into the AR9003 initval family while reusing stable AR9300 2.2 tables.
- TX gain variants integrate with regulatory, power, and board-design choices such as low OB/DB, high power, mixed OB/DB, and type6 modes.
- DFS-channel postamble data connects hardware register setup to radar-sensitive channel operation.

## Risks
- AR9580 includes several alternative TX gain profiles; selecting or editing the wrong one can alter RF output across multiple rates and bands.
- Shared alias use can hide changes inherited from AR9300 2.2 symbols.
- DFS-specific rows must remain correct for radar-channel operation; bad values may only appear under DFS regulatory testing or channel availability scenarios.

## Test/build signals
- Build signal: ath9k compiles with all AR9300 alias targets and local table initializers valid.
- Runtime signal: AR9580 1.0 hardware probes, resets, scans, associates, and transfers traffic across supported 2 GHz/5 GHz and HT20/HT40 modes.
- Targeted validation should cover each TX gain profile, no-XLNA RX gain path, Japan 2484 MHz handling, and DFS-channel operation.

# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar955x_1p0_initvals.h

## Purpose
This header stores AR955X 1.0 register initialization data for ath9k. It provides chip-specific MAC, baseband, radio, SoC, RX gain bound, TX gain, postamble, and fast-clock tables used to bring AR955X hardware from reset into an operating wireless mode.

## Important APIs/data structures
- Header guard: `INITVALS_955X_1P0_H`.
- Alias macros reuse shared AR9300 2.2 data for `ar955x_1p0_soc_postamble`, common RX gain tables, common RX gain without XLNA, and Japan 2484 MHz TX FIR coefficients.
- Important arrays include `ar955x_1p0_radio_postamble`, `ar955x_1p0_baseband_postamble`, `ar955x_1p0_radio_core`, `ar955x_1p0_modes_xpa_tx_gain_table`, `ar955x_1p0_mac_core`, `ar955x_1p0_baseband_core`, `ar955x_1p0_soc_preamble`, `ar955x_1p0_common_wo_xlna_rx_gain_bounds`, `ar955x_1p0_mac_postamble`, `ar955x_1p0_common_rx_gain_bounds`, `ar955x_1p0_modes_no_xpa_tx_gain_table`, and `ar955x_1p0_modes_fast_clock`.
- Two-column arrays represent all-mode register writes, five-column arrays represent band/channel-width variants, and nine-column TX gain arrays encode multiple mode/gain columns consumed by ath9k's gain-table programming.

## Control flow
The file itself has no functions. ath9k initialization code selects the AR955X 1.0 table set, writes all-mode core tables first, applies mode-specific postambles for the selected band/channel width, and then applies gain and clock tables based on board data and channel mode.

## Dependencies
- Requires `u32` and the ath9k initval array-consumer conventions.
- Depends on shared initval symbols named by macros, especially `ar9300_2p2_*`.
- Its AR955X-specific names are also reused by QCA953x/QCA956x headers through alias macros, making it a provider for related SoC variants.

## Integration points
- Integrated into AR9003/ath9k hardware setup for AR955X 1.0 devices.
- Provides shared tables referenced by QCA953x and QCA956x initval headers, so changes can affect more than AR955X.
- TX gain tables connect to board external-PA selection through XPA and no-XPA variants.

## Risks
- The nine-column TX gain arrays are easy to misalign; column-count errors may compile but produce wrong power/gain programming if consumers index the wrong mode.
- Shared aliases make edits higher blast radius than the filename suggests.
- Register values interact with RF calibration and regulatory limits; changes need hardware validation, not only compilation.

## Test/build signals
- Build signal: ath9k compiles with all alias targets resolved and no array initializer shape errors.
- Runtime signal: AR955X 1.0 devices probe, reset, scan, associate, and pass traffic in HT20/HT40 and 2 GHz/5 GHz combinations.
- Hardware validation should include XPA/no-XPA boards, fast-clock operation, and RX gain-bound behavior.

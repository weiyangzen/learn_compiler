# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar956x_initvals.h

## Purpose
This header provides QCA956x 1.0 ath9k initvals. It combines aliases to related AR955x/AR9300/AR9462/AR9331 tables with QCA956x-specific baseband, radio, TX gain, RX gain, and XLNA programming tables.

## Important APIs/data structures
- Header guard: `INITVALS_956X_H`.
- Alias macros reuse `ar955x_1p0_mac_core`, `ar9331_1p1_mac_postamble`, `ar955x_1p0_soc_preamble`, `ar9300_2p2_soc_postamble`, common no-XLNA RX gain data, DFS postamble data, RX gain bounds, and `ar9462_2p0_modes_fast_clock`.
- Locally defined arrays include `qca956x_1p0_baseband_core`, `qca956x_1p0_baseband_postamble`, `qca956x_1p0_radio_core`, `qca956x_1p0_radio_postamble`, `qca956x_1p0_baseband_core_txfir_coeff_japan_2484`, no-XPA/XPA/no-XPA-low-OB-DB/no-XPA-green TX gain tables, `qca956x_1p0_common_rx_gain_table`, and `qca956x_1p0_xlna_only`.
- This file uses two-column, three-column, and five-column table shapes depending on all-mode, mode-specific, and band/channel-width programming.

## Control flow
No executable logic is defined here. ath9k selects QCA956x initvals during hardware setup, applies aliased common tables where appropriate, and applies local baseband/radio/gain rows according to channel mode, XPA configuration, XLNA path, and regional/channel-specific needs.

## Dependencies
- Requires `u32`.
- Depends on multiple shared symbols from related chipset initval sets: AR955x, AR9331, AR9300 2.2, and AR9462.
- The local `xlna_only` and RX gain tables depend on the initval consumer understanding their five-column and two-column layouts.

## Integration points
- Integrates QCA956x into the broader AR9003 ath9k initval selection model without duplicating every inherited table.
- Local TX gain variants integrate with board PA topology and power-mode choices.
- The Japan 2484 MHz TX FIR coefficient table and DFS-channel postamble alias connect regulatory/channel-specific handling to this chip family.

## Risks
- Cross-family aliasing means updates in other initval headers can change QCA956x behavior indirectly.
- TX gain table selection is hardware-board sensitive; wrong XPA/no-XPA/green selection can reduce output power or violate expected calibration behavior.
- XLNA-only and RX gain settings may fail in subtle ways visible only through range, sensitivity, or per-band receive performance.

## Test/build signals
- Build signal: ath9k compiles with all shared alias targets visible.
- Runtime signal: QCA956x devices probe and pass traffic across channel widths, with correct behavior for XPA/no-XPA boards and XLNA paths.
- Additional checks should include Japan channel 2484 MHz handling, DFS-channel postamble use, and fast-clock operation.

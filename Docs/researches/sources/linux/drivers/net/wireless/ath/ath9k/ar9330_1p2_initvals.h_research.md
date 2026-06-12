# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9330_1p2_initvals.h

## Purpose

`ar9330_1p2_initvals.h` supplies AR9331/AR9330 1.2 revision initialization data. Compared with the 1.1 header, this file is a delta-oriented table set: it defines new 1.2 radio, baseband, postamble, RX gain, and high OB/DB TX gain data while aliasing many unchanged sections back to 1.1 tables.

## Important APIs/Data Structures

- Header guard: `INITVALS_9330_1P2_H`.
- Revision-sharing macros alias unchanged 1.2 names to 1.1 symbols:
  - TX gain variants `ar9331_modes_high_power_tx_gain_1p2`, `ar9331_modes_low_ob_db_tx_gain_1p2`, and `ar9331_modes_lowest_ob_db_tx_gain_1p2` all map to `ar9331_modes_high_ob_db_tx_gain_1p2`.
  - `ar9331_1p2_baseband_core_txfir_coeff_japan_2484`, `ar9331_1p2_xtal_25M`, `ar9331_1p2_xtal_40M`, `ar9331_1p2_soc_postamble`, `ar9331_1p2_mac_postamble`, `ar9331_1p2_soc_preamble`, `ar9331_1p2_mac_core`, and `ar9331_common_wo_xlna_rx_gain_1p2` reuse 1.1 definitions.
- 1.2-local arrays:
  - `ar9331_modes_high_ob_db_tx_gain_1p2[][5]` provides mode-specific TX gain programming.
  - `ar9331_1p2_radio_core[][2]`, `ar9331_1p2_baseband_core[][2]`, and `ar9331_common_rx_gain_1p2[][2]` provide all-mode core/gain rows.
  - `ar9331_1p2_baseband_postamble[][5]` provides mode-specific postamble rows.

## Control Flow

The file contains no active control flow. Revision dispatch outside the header selects this table set for AR9331 1.2 devices. The initialization engine then walks each chosen array in source order, selecting column 1 for all-mode arrays or the channel-mode column for five-column arrays. Macro aliases make several 1.2 initialization phases fall through to 1.1 data at compile time.

## Dependencies

- Requires `u32` from the kernel/ath9k type context.
- Depends directly on the 1.1 AR9331 header for aliased MAC, SOC, XTAL, no-XLNA RX gain, and Japan FIR symbols.
- Depends on the shared ath9k init-array ABI: column 0 is a register address, and column count is inferred by `INIT_INI_ARRAY`.
- Depends on the AR9003 initialization code selecting the 1.2 names rather than reaching into the local arrays directly.

## Integration Points

- Integrates with AR9331 1.2 hardware selection in the AR9003 init path.
- Supplies `iniRadio`, `iniBB`, `iniModesRxGain`, and `iniModesTxGain` data for revision 1.2.
- Reuses 1.1 `iniMac`, `iniSOC`, no-XLNA RX gain, crystal, and Japan CCK FIR data through macros.
- TX gain policy integration is intentionally collapsed: low, lowest, and high-power names all resolve to the same high OB/DB table for this revision.

## Risks

- The file relies heavily on aliases; maintainers can miss that a local-looking 1.2 symbol actually mutates when the 1.1 target changes.
- Consolidating all 1.2 TX gain policies onto one table may be intentional hardware guidance; introducing separate tables without board validation could regress power behavior.
- Array dimensions must remain aligned with the external programming code. A wrong width compiles poorly or programs incorrect mode columns.
- Since these are register constants, normal unit tests cannot prove RF correctness.

## Test/Build Signals

- Build signal: all 1.2 aliases resolve after the 1.1 and shared AR9300 initval headers are included in the expected order.
- Static signal: local arrays retain the correct `[2]` or `[5]` widths and initializer shape.
- Runtime signal: an AR9331 1.2 device should complete reset and calibration, use the intended 25 MHz or 40 MHz crystal table through the alias, and pass basic association/RX/TX checks under the configured TX/RX gain policies.

# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9330_1p1_initvals.h

## Purpose

`ar9330_1p1_initvals.h` provides the AR9331/AR9330 1.1 hardware initialization tables used by the ath9k AR9003 path. It is not executable logic; it is a data header containing register/value matrices for MAC, baseband, radio, SoC, crystal, RX gain, TX gain, and Japan channel 2484 MHz CCK FIR setup. The tables let shared init code program a 1.1 chip revision by selecting the proper table and the proper mode column.

## Important APIs/Data Structures

- Header guard: `INITVALS_9330_1P1_H`.
- Alias macros:
  - `ar9331_1p1_baseband_core_txfir_coeff_japan_2484` maps to the shared AR9300 2.2 Japan CCK FIR table.
  - `ar9331_modes_high_power_tx_gain_1p1` maps to `ar9331_modes_lowest_ob_db_tx_gain_1p1`, so high-power selection reuses the lowest OB/DB table for this revision.
- Two-column all-mode arrays use `static const u32 name[][2]` with `{ register, value }` rows. Important examples are `ar9331_1p1_radio_core`, `ar9331_1p1_baseband_core`, `ar9331_1p1_mac_core`, `ar9331_common_rx_gain_1p1`, and `ar9331_common_wo_xlna_rx_gain_1p1`.
- Five-column mode arrays use `static const u32 name[][5]` with `{ register, 5G_HT20, 5G_HT40, 2G_HT40, 2G_HT20 }` rows. Important examples are `ar9331_1p1_baseband_postamble`, `ar9331_1p1_mac_postamble`, `ar9331_1p1_soc_postamble`, and the TX gain tables.
- Crystal tables `ar9331_1p1_xtal_25M` and `ar9331_1p1_xtal_40M` are short all-mode register tables selected by platform clocking.

## Control Flow

This file has no functions or branches. Runtime control flow is external: the AR9003 initialization code wraps these C arrays in `struct ar5416IniArray` descriptors, then PHY reset/programming paths iterate rows and write register column 1 for all-mode arrays or a mode-specific column for five-column arrays. The array ordering is therefore the control sequence: preamble/core/postamble, gain, and additional crystal writes must remain in hardware-prescribed order.

## Dependencies

- Requires the ath9k type environment that defines `u32`.
- Depends on shared AR9300 initval symbols for the Japan CCK FIR alias.
- Depends on the ath9k init-array convention where column 0 is always the target register address and following columns are programmed values.
- The table names are consumed by AR9331 revision dispatch code; renaming or changing dimensions breaks `INIT_INI_ARRAY` users.

## Integration Points

- `ar9331_1p1_mac_core`, `ar9331_1p1_mac_postamble`, `ar9331_1p1_baseband_core`, `ar9331_1p1_baseband_postamble`, `ar9331_1p1_radio_core`, `ar9331_1p1_soc_preamble`, and `ar9331_1p1_soc_postamble` initialize the split AR9003 MAC/BB/radio/SOC arrays.
- `ar9331_common_rx_gain_1p1` and `ar9331_common_wo_xlna_rx_gain_1p1` are selected by RX gain policy.
- `ar9331_modes_lowest_ob_db_tx_gain_1p1`, `ar9331_modes_low_ob_db_tx_gain_1p1`, and `ar9331_modes_high_ob_db_tx_gain_1p1` are selected by TX gain policy; high-power aliases to the lowest table.
- `ar9331_1p1_xtal_25M` and `ar9331_1p1_xtal_40M` integrate with board/chip clock selection.

## Risks

- Values are opaque hardware calibration constants. A one-digit edit can silently degrade RF performance, regulatory behavior, or reset stability.
- Table width must match the programming path. A five-column table accidentally treated as all-mode data would program the wrong values.
- Macro aliases hide table sharing; changing the aliased target can alter multiple gain modes without an obvious local diff.
- Register ordering is meaningful for hardware bring-up, so sorting or deduplicating rows would be unsafe.

## Test/Build Signals

- Build signal: this header should compile when included by the ath9k AR9003 hardware file, with every referenced table name present and every macro alias resolving.
- Static validation signal: all arrays should retain consistent row widths, with register addresses in column 0 and no malformed initializer rows.
- Runtime signal: an AR9331 1.1 device should reset, load EEPROM, program the selected mode/gain tables, associate, and pass RX/TX smoke tests on 2.4 GHz channels, including clock variants when available.

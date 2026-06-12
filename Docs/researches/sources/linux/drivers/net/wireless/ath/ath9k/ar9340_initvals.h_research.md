# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9340_initvals.h

## Purpose

`ar9340_initvals.h` defines AR9340 1.0 register initialization tables for ath9k's AR9003-family hardware path. It covers radio, baseband, MAC, SOC preamble, multiple TX gain profiles, a 40 MHz radio-core adjustment, and a CUS227 board-specific TX gain table while reusing several AR9300 2.2 common tables through macros.

## Important APIs/Data Structures

- Header guard: `INITVALS_9340_H`.
- Shared-table aliases:
  - `ar9340_1p0_mac_postamble`, `ar9340_1p0_soc_postamble`, `ar9340Modes_fast_clock_1p0`, `ar9340Common_rx_gain_table_1p0`, `ar9340Common_wo_xlna_rx_gain_table_1p0`, `ar9340_1p0_baseband_core_txfir_coeff_japan_2484`, and `ar9340_1p0_baseband_postamble_dfs_channel` map to AR9300 2.2 tables.
- Core arrays:
  - `ar9340_1p0_radio_core[][2]`, `ar9340_1p0_radio_core_40M[][2]`, `ar9340_1p0_baseband_core[][2]`, `ar9340_1p0_mac_core[][2]`, and `ar9340_1p0_soc_preamble[][2]`.
- Mode-specific arrays:
  - `ar9340_1p0_radio_postamble[][5]` and `ar9340_1p0_baseband_postamble[][5]`.
  - TX gain families `ar9340Modes_lowest_ob_db_tx_gain_table_1p0`, `ar9340Modes_high_power_tx_gain_table_1p0`, `ar9340Modes_high_ob_db_tx_gain_table_1p0`, `ar9340Modes_low_ob_db_tx_gain_table_1p0`, `ar9340Modes_mixed_ob_db_tx_gain_table_1p0`, `ar9340Modes_low_ob_db_and_spur_tx_gain_table_1p0`, and `ar9340_cus227_tx_gain_table_1p0`.

## Control Flow

This header has no functions. External revision setup chooses AR9340 1.0 tables and loads them into `ar5416IniArray` descriptors. During reset/programming, common code iterates the descriptors in split phases and selects the proper column for the current 5 GHz/2.4 GHz and HT20/HT40 mode. The special `ar9340_1p0_radio_core_40M` table is an additional all-mode adjustment used when the board clock/hardware condition requires it.

## Dependencies

- Requires the ath9k/kernel `u32` type context.
- Depends on AR9300 2.2 initval symbols for common MAC/SOC postamble, fast-clock, RX gain, Japan FIR, and DFS-channel postamble aliases.
- Depends on the AR9003 init code honoring AR9340-specific board and gain policy decisions.
- The CUS227 table depends on board-selection logic outside this header.

## Integration Points

- `ar9340_1p0_mac_core`, `ar9340_1p0_baseband_core`, `ar9340_1p0_baseband_postamble`, `ar9340_1p0_radio_core`, `ar9340_1p0_radio_postamble`, and `ar9340_1p0_soc_preamble` integrate into the split init arrays.
- Shared aliases integrate AR9340 with existing AR9300 2.2 common tables to avoid duplicate definitions.
- TX gain arrays integrate with gain-table selection for lowest, low, high, high-power, mixed, low/spur, and CUS227 cases.
- `ar9340_1p0_radio_core_40M` integrates as an additional table for 40 MHz radio-core configuration.

## Risks

- AR9340 mixes local tables and shared AR9300 aliases; changing a shared AR9300 table can affect AR9340 behavior indirectly.
- TX gain table selection has regulatory and board-specific impact. The CUS227 table should not be selected for unrelated boards.
- Five-column arrays must preserve column order. Swapping HT20/HT40 or 2G/5G values would be hard to detect at compile time.
- The radio-core 40 MHz adjustment is small but hardware-sensitive; omitting or applying it under the wrong condition may break bring-up.

## Test/Build Signals

- Build signal: AR9340 symbols and all AR9300 alias targets resolve during ath9k compilation.
- Static signal: initializer row counts and widths remain consistent with `[2]` all-mode and `[5]` mode-specific conventions.
- Runtime signal: AR9340 hardware should reset cleanly, program fast-clock and DFS-related shared tables, select the correct gain profile, and pass basic RX/TX tests across 2.4 GHz and 5 GHz modes where supported.

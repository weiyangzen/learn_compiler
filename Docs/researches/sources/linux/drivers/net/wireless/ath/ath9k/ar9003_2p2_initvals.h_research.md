# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_2p2_initvals.h

## Purpose

`ar9003_2p2_initvals.h` is a generated-style hardware initialization table header for AR9003 2.2 ath9k devices. It contains static `u32` register/value arrays that seed radio, MAC, SoC, baseband, receive gain, transmit gain, PCIe PHY, Japan 2484 MHz, DFS-channel, and fast-clock settings. The file has no executable functions; its purpose is to provide mode-specific and all-mode register programming data consumed by the AR9003 hardware initialization path elsewhere in the driver.

## Important APIs/Data Structures

- Header guard: `INITVALS_9003_2P2_H`.
- All tables are `static const u32` arrays.
- Two-column tables use `{ address, allmodes_value }`, for example `ar9300_2p2_radio_core[][2]`, `ar9300_2p2_baseband_core[][2]`, `ar9300_2p2_mac_core[][2]`, and `ar9300_2p2_soc_preamble[][2]`.
- Five-column mode tables use `{ address, 5G_HT20, 5G_HT40, 2G_HT40, 2G_HT20 }`, for example `ar9300_2p2_radio_postamble[][5]`, `ar9300_2p2_mac_postamble[][5]`, `ar9300_2p2_baseband_postamble[][5]`, and the multiple `ar9300Modes_*_tx_gain_table_2p2[][5]` arrays.
- Three-column tables use narrower mode splits, such as `ar9300Modes_fast_clock_2p2[][3]` with 5 GHz HT20/HT40 values and `ar9300_2p2_baseband_postamble_dfs_channel[][3]` with 5 GHz and 2 GHz DFS-channel values.
- TX gain variants include lowest OB/DB, high power, high OB/DB, mixed OB/DB, type5, and low OB/DB tables.
- RX gain variants include `ar9300Common_rx_gain_table_2p2` and `ar9300Common_wo_xlna_rx_gain_table_2p2`.

## Control Flow

This file has declarative control flow only: callers select a table and iterate rows, writing each address/value pair to hardware registers. The table shape controls selection:

- Core/preamble tables apply one value for all modes.
- Postamble and gain tables require a channel-mode column selection.
- Specialized tables override or supplement normal initialization for fast clock, PCIe PHY clock-request/L1 behavior, Japan channel 2484, and DFS channels.

Because no functions exist in this file, all sequencing, conditional chip selection, and register write mechanics live outside this source file.

## Dependencies

- Depends on the kernel/Atheros type `u32` being defined before inclusion.
- Depends on the including translation unit to know the table naming contract and row widths.
- Depends on AR9003 register address semantics; addresses are raw numeric constants in this file.
- Has no local `#include` directives and no runtime dependencies.

## Integration Points

- Integrated by ath9k AR9003 initialization code that includes this header and chooses tables for AR9003 2.2 hardware.
- The mode-column tables integrate with channel mode selection for 5 GHz HT20, 5 GHz HT40, 2 GHz HT40, and 2 GHz HT20.
- TX gain tables integrate with board/eeprom or regulatory gain-mode decisions.
- RX gain tables integrate with antenna/front-end configuration, including the no-external-LNA variant.
- DFS, fast-clock, PCIe PHY, and Japan 2484 tables are narrow override sets that likely layer onto the broader baseband/MAC/radio programming sequence.

## Risks

- Raw register tables are difficult to validate by inspection; a single wrong address or value can cause device bring-up, calibration, power, or regulatory failures.
- Row-width mismatches between table declarations and consumers would compile but can still be misused if a caller assumes the wrong column layout.
- The many TX gain variants contain repeated address regions with subtle value differences, increasing copy/paste and board-selection risk.
- Tables encode hardware knowledge without symbolic field names, making regressions hard to diagnose without hardware tests.
- Because arrays are `static const` in a header, each including C file can receive private copies unless compiler/linker optimization removes duplication.

## Test/Build Signals

- Basic build signal: the header must compile wherever included with `u32` available and with no duplicate external symbols, which `static const` avoids.
- Initialization tests need real or emulated AR9003 hardware paths that apply these tables and verify register writes.
- RF validation should cover 2 GHz/5 GHz, HT20/HT40, fast-clock, DFS, Japan 2484, RX gain with and without external LNA, and each selected TX gain table.
- The file itself has no unit-testable behavior beyond table shape and symbol availability checks.

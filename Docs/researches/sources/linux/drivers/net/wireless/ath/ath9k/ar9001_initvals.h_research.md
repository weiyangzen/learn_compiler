# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9001_initvals.h

## Purpose

This header provides static initialization register tables for AR9001-era ath9k devices, primarily AR9100 and AR9160 variants. The tables are consumed by the AR9002 hardware setup code to seed baseband, MAC/PCU, ADDAC, and analog bank programming for different bands and channel widths.

## Important APIs/Data Structures

- `ar5416Modes_9100[][5]` and `ar5416Modes_9160[][5]` are mode-indexed register tables. Column 0 is the register address and the remaining columns correspond to `5G_HT20`, `5G_HT40`, `2G_HT40`, and `2G_HT20`.
- `ar5416Common_9100[][2]` and `ar5416Common_9160[][2]` contain register/value pairs that apply across all channel modes for their revisions.
- `ar5416Bank6TPC_9100[][3]` contains analog bank 6 transmit-power-control data with separate 5 GHz and 2 GHz columns.
- `ar5416Addac_9100[][2]`, `ar5416Addac_9160[][2]`, and `ar5416Addac_9160_1_1[][2]` contain ADDAC serial programming data.
- There are no functions in this file. Its public surface is the set of `static const u32` arrays included into C translation units.

## Control Flow

- The file itself has no runtime control flow; control is driven by code that selects and writes these arrays.
- `ar9002_hw_init_mode_regs()` selects `ar5416Modes_9160`, `ar5416Common_9160`, and one of the AR9160 ADDAC arrays for AR9160 revisions. It selects `ar5416Modes_9100`, `ar5416Common_9100`, and `ar5416Addac_9100` for AR9100-or-later non-9160 legacy devices.
- For non-AR9280 devices, `ar9002_hw_init_mode_regs()` also points `ah->iniBank6` at `ar5416Bank6TPC_9100` when the chip is not AR5416.
- Later, `ar5008_hw_process_ini()` writes the selected mode/common/ADDAC arrays, and `ar5008_hw_set_rf_regs()` copies and writes bank 6 data through the legacy analog-bank path.

## Dependencies

- This header assumes the includer has already provided `u32` and the `INIT_INI_ARRAY`/`STATIC_INI_ARRAY` style infrastructure used by ath9k init code.
- It is directly included by `ar9002_hw.c`, alongside `ar5008_initvals.h` and `ar9002_initvals.h`.
- Its register addresses and values depend on the register definitions and write semantics used by `ar5008_phy.c` and `ar9002_hw.c`.

## Integration Points

- The arrays integrate with `struct ath_hw` fields such as `iniModes`, `iniCommon`, `iniAddac`, and `iniBank6`.
- Mode table column ordering must match the mode-index calculation in `ar5008_hw_process_ini()`: 5 GHz HT20 uses index 1, 5 GHz HT40 uses index 2, 2 GHz HT40 uses index 3, and 2 GHz HT20 uses index 4.
- Bank 6 data feeds `ah->analogBank6Data`, where EEPROM OB/DB fields may be patched before register writes.
- ADDAC tables may be copied into writable memory by `ar9002_hw_init_mode_regs()` for revisions that need a CLKDRV override.

## Risks

- Table shape is part of the ABI between the header and the init code. Adding, removing, or reordering columns without changing mode-index logic can program the wrong values.
- The register arrays are large literal datasets with minimal semantic naming. Review errors are easy, and many mistakes would only appear as hardware instability.
- Because the arrays are `static const` in a header, each includer gets a private definition. That is intentional for the existing include pattern but unsuitable for broad inclusion in unrelated C files.
- ADDAC and bank writes target analog serial programming paths. A single bad value may affect calibration, RF sensitivity, or transmit output rather than causing a direct software failure.

## Test/Build Signals

- Build signal: inclusion through `ar9002_hw.c` verifies that all array names referenced by AR9001 selection branches are available and have compatible initializer syntax.
- Initialization signal: `ar9002_hw_init_mode_regs()` successfully assigning `ah->iniModes`, `ah->iniCommon`, `ah->iniAddac`, and `ah->iniBank6` for AR9100/AR9160 revisions is the first runtime checkpoint.
- Reset signal: successful `ar5008_hw_process_ini()` completion after these arrays are selected indicates that row and column counts are coherent enough for register programming.
- Hardware signal: stable channel bring-up, calibration completion, valid noise-floor readings, and absence of baseband or MAC hang checks firing are the meaningful validation points for these tables.

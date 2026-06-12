# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/table.c

## Purpose
`table.c` contains the static hardware-programming tables for RTL8821AE and RTL8812AE. These arrays provide PHY register values, per-rate power-group data, RF radio parameters, MAC register setup, AGC tables, and transmit-power limit strings consumed by chip initialization and calibration code.

## Important APIs/data structures
- PHY register arrays and lengths:
  - `RTL8812AE_PHY_REG_ARRAY`, `RTL8812AE_PHY_REG_1TARRAYLEN`
  - `RTL8821AE_PHY_REG_ARRAY`, `RTL8821AE_PHY_REG_1TARRAYLEN`
- PHY power-group arrays and lengths:
  - `RTL8812AE_PHY_REG_ARRAY_PG`, `RTL8812AE_PHY_REG_ARRAY_PGLEN`
  - `RTL8821AE_PHY_REG_ARRAY_PG`, `RTL8821AE_PHY_REG_ARRAY_PGLEN`
- RF radio arrays and lengths:
  - `RTL8812AE_RADIOA_ARRAY`, `RTL8812AE_RADIOA_1TARRAYLEN`
  - `RTL8812AE_RADIOB_ARRAY`, `RTL8812AE_RADIOB_1TARRAYLEN`
  - `RTL8821AE_RADIOA_ARRAY`, `RTL8821AE_RADIOA_1TARRAYLEN`
- MAC/AGC arrays and lengths:
  - `RTL8812AE_MAC_REG_ARRAY`, `RTL8812AE_MAC_1T_ARRAYLEN`
  - `RTL8821AE_MAC_REG_ARRAY`, `RTL8821AE_MAC_1T_ARRAYLEN`
  - `RTL8812AE_AGC_TAB_ARRAY`, `RTL8812AE_AGC_TAB_1TARRAYLEN`
  - `RTL8821AE_AGC_TAB_ARRAY`, `RTL8821AE_AGC_TAB_1TARRAYLEN`
- Transmit-power limit tables:
  - `RTL8812AE_TXPWR_LMT`, `RTL8812AE_TXPWR_LMT_ARRAY_LEN`
  - `RTL8821AE_TXPWR_LMT`, `RTL8821AE_TXPWR_LMT_ARRAY_LEN`

## Control flow
- This file has no functions. The only control-like behavior is table encoding: arrays contain register/value pairs plus conditional markers used by external parser routines.
- Length variables are computed with `ARRAY_SIZE()` so consumers can iterate tables without hard-coded counts.
- String power-limit tables encode regulatory/bandwidth/rate/channel/path constraints for external parsing.

## Dependencies
- Includes `<linux/kernel.h>` for `ARRAY_SIZE()` and `table.h` for symbol declarations.
- Consumers are chip PHY/MAC/RF configuration routines that know the Realtek table encoding.

## Integration points
- RF configuration in `rf.c` calls header/table loader functions that ultimately consume these radio arrays.
- PHY/MAC/AGC initialization code in the RTL8821AE driver selects RTL8812AE or RTL8821AE arrays based on hardware type.
- Transmit-power-limit parsing uses the exported string arrays to populate regulatory power constraints.
- `table.h` exposes these symbols to the rest of the driver.

## Risks
- The arrays are opaque hardware data. A single wrong register/value pair can break RF bring-up, AGC calibration, channel operation, or regulatory power limits.
- Conditional marker values mixed into register arrays require parser compatibility; reformatting or truncating entries can change initialization behavior.
- Length variables are mutable `u32`, not `const`, so accidental writes elsewhere would corrupt table iteration.
- Power-limit strings must stay aligned with parser expectations for band, bandwidth, rate section, regulatory domain, and channel format.
- RTL8812AE and RTL8821AE tables live together; selecting the wrong one will program incompatible hardware.

## Test/build signals
- Compilation validates that all declared symbols in `table.h` are defined.
- Runtime initialization should complete PHY/MAC/RF/AGC table loading without table-parse failures.
- Wireless bring-up, scanning, association, 2.4/5 GHz operation, and regulatory power checks are the practical validation signals.
- Table length values should match `ARRAY_SIZE()` at build time and be nonzero for all arrays used by the detected hardware.

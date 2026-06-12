# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/table.c

## Purpose
`table.c` stores generated/static register programming tables for RTL8723AE MAC, baseband, RF path A, power-group offsets, and AGC. These tables are consumed by `phy.c` and `rf.c` during hardware initialization and calibration setup.

## Important APIs and Data Structures
- `RTL8723EPHY_REG_1TARRAY` contains baseband register/value pairs for 1T operation.
- `RTL8723EPHY_REG_ARRAY_PG` contains baseband power-group triples: register, bitmask, and data.
- `RTL8723E_RADIOA_1TARRAY` contains RF path A register/value pairs and delay sentinels.
- `RTL8723EMAC_ARRAY` contains MAC register/value byte pairs.
- `RTL8723EAGCTAB_1TARRAY` contains AGC table register/value pairs.

## Control Flow
This file has no executable functions. Control flow is data-driven in consumers:
- `phy.c` iterates MAC and BB arrays in steps of two.
- `phy.c` iterates the power-group array in steps of three to capture original TX power offsets.
- `phy.c`/`rf.c` interpret `0xfe` through `0xf9` entries as delay sentinels for RF/BB configuration.
- AGC entries are written sequentially as BB register updates.

## Dependencies
- Includes `table.h` for array length constants and extern declarations.
- Values are tied to RTL8723AE hardware documentation and Realtek-generated parameter tables.

## Integration Points
- `rtl8723e_phy_mac_config()` writes `RTL8723EMAC_ARRAY`.
- `_rtl8723e_phy_config_bb_with_headerfile()` writes `RTL8723EPHY_REG_1TARRAY` and `RTL8723EAGCTAB_1TARRAY`.
- `_rtl8723e_phy_config_bb_with_pgheaderfile()` reads `RTL8723EPHY_REG_ARRAY_PG`.
- `rtl8723e_phy_config_rf_with_headerfile()` writes `RTL8723E_RADIOA_1TARRAY`.

## Risks
- Array length macros in `table.h` must match actual initializer counts exactly.
- Table values are opaque hardware constants; accidental formatting or value changes can break RF/BB bring-up or TX power.
- Delay sentinel values rely on consumer logic; inserting a real register equal to a sentinel value would be interpreted as a delay.

## Test and Build Signals
- Compile catches length mismatches only indirectly through declared array sizes and initializer counts.
- Runtime validation is successful MAC/BB/RF init, stable RX sensitivity, correct AGC behavior, and expected TX power.

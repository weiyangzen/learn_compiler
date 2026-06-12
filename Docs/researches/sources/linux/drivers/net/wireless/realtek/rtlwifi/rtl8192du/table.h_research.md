# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/table.h

## Purpose
This header declares RTL8192DU hardware configuration tables and their fixed lengths. It is the typed contract between the raw table definitions in `table.c` and the parser/configuration code in `phy.c`.

## Important APIs/Data Structures
- Length macros: `PHY_REG_2T_ARRAYLENGTH`, `PHY_REG_ARRAY_PG_LENGTH`, `RADIOA_2T_ARRAYLENGTH`, `RADIOB_2T_ARRAYLENGTH`, internal-PA radio lengths, `MAC_2T_ARRAYLENGTH`, and AGC table lengths.
- Extern arrays for PHY registers, power-group data, radio A/B data, MAC registers, and AGC tables.
- All data is exposed as `const u32` arrays.

## Control Flow
The header contains no executable control flow. It constrains the loops in `phy.c` by providing compile-time lengths for table walks.

## Dependencies
- Assumes `u32` is available from includers or from the implementation file's `<linux/types.h>`.
- The table semantics depend on local PHY configuration code rather than on this header.

## Integration Points
- Included by `table.c` for definitions and by `phy.c` for table access.
- Changes to lengths must be coordinated with the generated table arrays and with any parser that steps through pairs or tuples.

## Risks
- Incorrect length constants can cause incomplete programming or out-of-bounds reads during initialization.
- The header exposes raw arrays without metadata about format, so maintainers must know which parser handles each table.
- Adding new tables requires both declaration and consumer changes.

## Test/Build Signals
- Compile-time array-size checks happen implicitly through fixed-size definitions in `table.c`.
- Runtime validation is indirect through successful `rtl92du_phy_mac_config()`, `rtl92du_phy_bb_config()`, and RF table loading.

# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/table.h

## Purpose
This header declares RTL8723BE static initialization tables and their length variables for PHY, RF, MAC, AGC, and power-group programming.

## Important APIs/Data Structures
- Extern declarations for `RTL8723BEPHY_REG_1TARRAY`, `RTL8723BEPHY_REG_ARRAY_PG`, `RTL8723BE_RADIOA_1TARRAY`, `RTL8723BEMAC_1T_ARRAY`, and `RTL8723BEAGCTAB_1TARRAY`.
- Companion length variables use the same names with `LEN` suffix and are defined from `ARRAY_SIZE` in `table.c`.
- All table data uses `u32`.

## Control Flow
The header is declarative. Runtime flow is in PHY/RF table loaders that include this header, select an array, and iterate according to the corresponding length.

## Dependencies
- Includes `<linux/types.h>` for `u32`.
- Must stay synchronized with the global definitions in `table.c`.

## Integration Points
- Used by RTL8723BE PHY/RF configuration code to access vendor initialization data.
- Included by `sw.c`, making table symbols visible to the driver integration unit.

## Risks
- Length variables are mutable globals, so accidental writes by consumers would corrupt iteration bounds.
- The header does not describe the table encoding; consumers need separate knowledge of pair and condition formats.
- Missing or mismatched table definitions cause link failures rather than compile-time type errors.

## Test/Build Signals
- Build signal: declarations resolve to definitions in `table.c`.
- Runtime signal: no direct runtime behavior; table application success is visible through PHY/RF initialization and normal wireless operation.

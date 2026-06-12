# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/table.h

## Purpose
This header declares the static RTL8192CE hardware configuration tables and their expected lengths.

## Important APIs/Data Structures
It defines length macros for PHY register tables, the PHY power-index page table, RF path A/B tables for 1T and 2T configurations, the MAC table, and AGC tables. It declares extern `u32` arrays implemented in `table.c` for each table.

## Control Flow
The header has no runtime flow. The length macros guide loops in `phy.c`, where loaders step through arrays as address/value pairs or register/mask/data triples.

## Dependencies
It includes `<linux/types.h>` for `u32`. The declared arrays are defined in `table.c`; users also require register access helpers and register definitions to apply the data.

## Integration Points
`phy.c` is the direct consumer, selecting tables based on chip version and RF type during MAC, BB, RF, AGC, and power-index setup. `hw.c` uses these tables indirectly as part of the hardware initialization sequence.

## Risks
Length macros must remain synchronized with `table.c`. Incorrect lengths can omit required programming or read past table contents. Since the arrays are extern globals, any future const-correctness or section-placement changes must update both declaration and definition.

## Test/Build Signals
Compiler array-size checks validate declared lengths against definitions. Runtime validation requires successful MAC/BB/RF initialization and stable wireless behavior on RTL8192CE/RTL8188CE hardware.

# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/table.h

## Purpose

`table.h` declares the RTL8188EE static hardware initialization tables and their lengths. It is the public data contract between table storage in `table.c` and the initialization code that streams those values into hardware.

## Important APIs/Data Structures

The important symbols are length macros and extern arrays:

- `RTL8188EEPHY_REG_1TARRAYLEN` with `RTL8188EEPHY_REG_1TARRAY`
- `RTL8188EEPHY_REG_ARRAY_PGLEN` with `RTL8188EEPHY_REG_ARRAY_PG`
- `RTL8188EE_RADIOA_1TARRAYLEN` with `RTL8188EE_RADIOA_1TARRAY`
- `RTL8188EEMAC_1T_ARRAYLEN` with `RTL8188EEMAC_1T_ARRAY`
- `RTL8188EEAGCTAB_1TARRAYLEN` with `RTL8188EEAGCTAB_1TARRAY`

No functions are declared.

## Control Flow

The header has no runtime control flow. It allows consumer code to loop over arrays using the length macros.

## Dependencies

It includes `<linux/types.h>` for `u32`. Consumers must know the layout of each array: register/value pairs for most arrays and register/mask/value triples for power-group data.

## Integration Points

Hardware and PHY configuration code include this header to access table symbols. `sw.c` includes it as part of the RTL8188EE module build, and RF/PHY loader routines use the radio and PHY tables during initialization.

## Risks

Length constants are manually maintained. If they diverge from `table.c`, consumers can skip entries or read past array bounds. The header does not encode stride, table purpose, or RF path applicability beyond names, so misuse is possible at compile time.

## Test/Build Signals

Build/link success checks that all extern arrays are defined. Runtime validation is indirect: successful MAC/PHY/RF initialization, no table-loader errors, stable radio behavior, and no memory-safety reports from table iteration.

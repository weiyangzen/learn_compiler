# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_processpptables.h

## Purpose
`vega12_processpptables.h` declares the Vega12 PowerPlay table function table and defines Vega12 I2C line identifiers used when translating VBIOS/SMU table data for board sensors and controllers.

## Important APIs/data structures
- `enum Vega12_I2CLineID` names logical Atom/PowerPlay I2C line IDs for DDC1 through DDC6, SCL/SDA, and VGA DDC.
- `Vega12_I2C_*` macros map those logical lines to concrete data and clock pin identifiers used by the table-processing code or related firmware table fields.
- `extern const struct pp_table_func vega12_pptable_funcs;` exposes the parser lifecycle table implemented in `vega12_processpptables.c`.

## Control flow
- The header has no runtime control flow.
- During Vega12 hwmgr initialization, `vega12_hwmgr_init()` assigns `hwmgr->pptable_func` to `&vega12_pptable_funcs`, which lets common initialization call the PPTable parser and cleanup routines.

## Dependencies
- Includes `hwmgr.h` for `struct pp_table_func`.
- Depends on the implementation file to define `vega12_pptable_funcs`.
- The I2C constants must align with the VBIOS and SMU table encodings consumed by the PowerPlay table parser.

## Integration points
- `vega12_hwmgr.c` includes this header to wire the PPTable parser into the hwmgr.
- `vega12_processpptables.c` includes this header for the function-table declaration and I2C definitions.
- The parsed SMU PPTable ultimately feeds Vega12 SMU initialization in `vega12_hwmgr.c`.

## Risks
- I2C line constants are raw numeric protocol values; incorrect values would silently point board-management operations at the wrong GPIO/I2C pins.
- This header exposes only the function table, so parser failures surface later through generic PPTable initialization rather than through direct typed APIs.
- If `struct pp_table_func` changes, this declaration and its implementation must remain synchronized.

## Test/build signals
- Compilation confirms that `struct pp_table_func` is visible and that `vega12_pptable_funcs` has exactly one compatible definition.
- Runtime validation is indirect through successful PowerPlay table initialization and correct sensor/controller I2C metadata in the SMU PPTable.

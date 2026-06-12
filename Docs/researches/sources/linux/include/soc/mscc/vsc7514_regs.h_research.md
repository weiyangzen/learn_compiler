# Research: sources/linux/include/soc/mscc/vsc7514_regs.h

## Purpose
This header declares chip-specific register metadata for the VSC7514 Ocelot switch variant. It exposes the VCAP property table, regfield table, and target register-map table used by the generic Ocelot driver code.

## Important APIs/Data Structures
The file declares `extern struct vcap_props vsc7514_vcap_props[]`, `extern const struct reg_field vsc7514_regfields[REGFIELD_MAX]`, and `extern const u32 *vsc7514_regmap[TARGET_MAX]`. These declarations connect generic structures from Ocelot/VCAP code with VSC7514-specific data defined elsewhere.

## Control Flow
There is no runtime control flow in this header. During probe or initialization, VSC7514 driver code can select these arrays and pass them to generic Ocelot setup routines.

## Dependencies
It includes `<soc/mscc/ocelot_vcap.h>`, which supplies `struct vcap_props` and indirectly the Ocelot target and field types. It also depends on `struct reg_field`, `REGFIELD_MAX`, `TARGET_MAX`, and `u32` being available through the included Ocelot headers.

## Integration Points
The declarations are the boundary between common Ocelot logic and the VSC7514 register layout. Consumers use the regmap table for register offsets, regfields for named bit ranges, and VCAP properties for classifier packing.

## Risks
Array dimensions must match the enums used by common code. If `TARGET_MAX`, `REGFIELD_MAX`, or VCAP block definitions change without updating the backing arrays, drivers may index invalid or mismatched hardware metadata.

## Test/Build Signals
Build signals include successful linkage against definitions of the three extern arrays. Runtime signals include VSC7514 probe success, valid target register access, VCAP rule programming, and no out-of-bounds table accesses.

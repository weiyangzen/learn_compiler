# Research: sources/linux/drivers/regulator/mc13xxx.h

## Purpose
This local header defines the shared data model and descriptor-construction macros used by MC13xxx regulator drivers. It is the contract between the common MC13xxx regulator core and chip-specific files.

## Important APIs/Data Structures
`struct mc13xxx_regulator` wraps a `struct regulator_desc` with chip-specific enable and voltage selector metadata: enable register/mask, voltage selector register/mask, and voltage-table pointer. `struct mc13xxx_regulator_priv` stores the parent `struct mc13xxx`, regulator count, selected chip table, and a flexible array of registered `regulator_dev` pointers. `struct mc13xxx_regulator_init_data` carries parsed regulator IDs, init data, and OF nodes. The header declares common regulator ops and DT helper functions. Macros such as `MC13xxx_DEFINE`, `MC13xxx_FIXED_DEFINE`, `MC13xxx_GPO_DEFINE`, `MC13xxx_DEFINE_SW`, and `MC13xxx_DEFINE_REGU` build consistent descriptor/table entries.

## Control Flow
The header itself has no runtime control flow, but its macros determine how chip files populate descriptors consumed by the shared core. Selectable regulators get voltage tables, selector masks, and common ops. Fixed and GPO regulators use table-backed fixed output metadata and supplied ops. The probe paths in chip files allocate `mc13xxx_regulator_priv`, point it at the macro-generated table, then register descriptors defined with these macros.

## Dependencies
It includes the regulator driver API and forward references the MC13xxx MFD type through fields in structures used by implementation files. It depends on chip files passing valid prefix constants, register fields, voltage arrays, and operation tables.

## Integration Points
The header integrates `mc13xxx-regulator-core.c` with MC13783 and MC13892 regulator implementations. It also defines the init-data structure returned by the shared DT parser and consumed by each chip-specific probe loop.

## Risks
Macro-generated descriptors hide important field relationships: `_voltages`, `_reg`, `_vsel_reg`, and generated mask-name conventions must be correct in every chip file. The flexible array member in `mc13xxx_regulator_priv` requires allocation with `struct_size()`. Because macros embed `ARRAY_SIZE(_voltages)`, voltage arrays must be visible at compile time and must match selector masks.

## Test/Build Signals
The main build signal is whether chip files compile after macro expansion and link against the common core declarations. Review should focus on generated descriptor names, IDs, masks, `n_voltages`, and ops assignments. Any new MC13xxx chip should compile with both platform-data and OF parsing paths.

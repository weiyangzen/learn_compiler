# Research: sources/linux/include/linux/mfd/syscon.h

## Purpose
This header exposes the generic syscon regmap lookup and registration API used by drivers that share system-controller register blocks.

## Important APIs and Data Structures
The dominant symbol family is `SYSCON_H` across 80 lines. Representative macros/constants: none declared in this header. Enums and enum-style groups: none declared in this header. Referenced shared structs: `device_node`, `regmap`. Callable interfaces or inline helpers: `device_node_to_regmap`, `syscon_node_to_regmap`, `syscon_regmap_lookup_by_compatible`, `of_syscon_register_regmap`.

## Control Flow
Consumers include the header, initialize any shared objects such as none declared in this header, then call exported helpers such as `device_node_to_regmap`, `syscon_node_to_regmap`, `syscon_regmap_lookup_by_compatible`, `of_syscon_register_regmap` around regmap or bus operations. The constants determine which register offsets, masks, and enum IDs are used for each runtime path.

## Dependencies
Direct includes are `linux/err.h`, `linux/errno.h`. It references kernel-facing types such as `device_node`, `regmap`.

## Integration Points
Integration points include device-tree compatible and phandle lookups, platform drivers that request syscon regmaps, and subsystem code that updates shared SoC control registers.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Syscon registers are often shared across subsystems, so read-modify-write users must preserve unrelated bits and coordinate ownership.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; call sites build against helper prototypes such as `device_node_to_regmap`, `syscon_node_to_regmap`, `syscon_regmap_lookup_by_compatible`, `of_syscon_register_regmap`; device-tree compatible/phandle lookups resolve to the intended regmap.

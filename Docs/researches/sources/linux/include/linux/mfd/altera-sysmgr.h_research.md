# Research: sources/linux/include/linux/mfd/altera-sysmgr.h

## Purpose
This header exposes a lookup helper for obtaining an Altera system-manager regmap from a firmware/device-tree phandle. It is a small integration shim for drivers that need shared access to system-manager registers.

## Important APIs and Data Structures
`altr_sysmgr_regmap_lookup_by_phandle(struct device_node *np, const char *property)` returns a `struct regmap *` when `CONFIG_MFD_ALTERA_SYSMGR` is enabled. When the configuration is disabled, an inline stub returns `ERR_PTR(-ENOTSUPP)`.

The header forward-declares `struct device_node` and relies on regmap being visible through included firmware/system headers or consuming code.

## Control Flow
Consumers call the lookup function with their own device-tree node and the property name containing the sysmgr phandle. In enabled builds, the implementation resolves the phandle and returns the shared regmap. In disabled builds, callers receive an error pointer and should fail gracefully or skip optional sysmgr behavior.

## Dependencies
The header includes Linux error helpers, errno definitions, and Intel Stratix10 SMC firmware definitions. The real lookup path depends on `CONFIG_MFD_ALTERA_SYSMGR` and device-tree firmware data.

## Integration Points
Integration points include platform drivers that need system-manager register access without owning the sysmgr device, device-tree bindings that provide phandles, regmap-based register operations, and Stratix10/Altera firmware-mediated system control paths.

## Risks
The disabled stub returns an error pointer, not `NULL`; callers must use `IS_ERR()` or `PTR_ERR()` patterns. Missing or misspelled phandle properties will look like lookup failures. Because the returned regmap is shared, consumers must coordinate field ownership and avoid broad writes to registers used by other subsystems.

## Test and Build Signals
Build signals include consumers compiling in both enabled and disabled `CONFIG_MFD_ALTERA_SYSMGR` builds. Runtime signals include successful phandle resolution, `IS_ERR()` handling in optional users, and safe regmap reads/writes to documented sysmgr fields.

# Research: sources/linux/drivers/mtd/maps/physmap-versatile.c

## Purpose
`physmap-versatile.c` adds ARM Integrator, Versatile, and RealView flash-protection/VPP handling to OF physmap flash.

## Important APIs/Data Structures
The exported helper is `of_flash_probe_versatile()`. It uses `syscon_match` to locate a system-controller regmap and selects one of `ap_flash_set_vpp()`, `cp_flash_set_vpp()`, or `versatile_flash_set_vpp()` as `map->set_vpp`. `ap_flash_init()` also unlocks and configures the Integrator/AP external bus interface.

## Control Flow
The helper ignores nodes not compatible with `arm,versatile-flash`. On first matching node it locates the syscon, remembers the flash-protection type, and then assigns platform-specific VPP/write-enable callbacks. Integrator/AP also clears protection bits, unlocks EBI, enables write cycles, and relocks EBI.

## Dependencies
The file depends on OF, OF address mapping, syscon/regmap, MTD map APIs, and ARM platform register layouts.

## Integration Points
`physmap-core.c` calls this helper during OF setup. The callback installed in `map->set_vpp` is later used by flash chip drivers when writes or erases require voltage/write-enable changes.

## Risks
`syscon_regmap` and protection type are static globals, assuming one relevant system controller. Wrong compatible data can toggle the wrong protection bits. Failure to find EBI on Integrator/AP prevents flash initialization.

## Test/Build Signals
Build is gated by `CONFIG_MTD_PHYSMAP_VERSATILE`. Runtime logs identify the selected flash-protection type or errors setting VPP/syscon/EBI state.

# Research: sources/linux/drivers/mtd/maps/physmap-versatile.h

## Purpose
This header declares the Versatile/Integrator/RealView physmap helper and provides a no-op fallback when that optional support is disabled.

## Important APIs/Data Structures
The API is `of_flash_probe_versatile(struct platform_device *pdev, struct device_node *np, struct map_info *map)`. It can install a VPP/write-protection callback into the supplied `map_info`.

## Control Flow
With `CONFIG_MTD_PHYSMAP_VERSATILE`, calls resolve to `physmap-versatile.c`. Without it, the inline fallback returns `0`, allowing generic physmap OF initialization to continue.

## Dependencies
The header depends on OF declarations and MTD map types. The real implementation depends on syscon/regmap and platform-specific register definitions.

## Integration Points
`physmap-core.c` includes this header and calls the helper for each OF map. The fallback avoids conditional code in the core physmap driver.

## Risks
If disabled on hardware that needs this support, writes may fail because VPP or write-enable callbacks are absent. Header and implementation prototype drift would break the build.

## Test/Build Signals
Build should be tested with `CONFIG_MTD_PHYSMAP_VERSATILE` enabled and disabled. Runtime fallback produces no Versatile-specific initialization messages.

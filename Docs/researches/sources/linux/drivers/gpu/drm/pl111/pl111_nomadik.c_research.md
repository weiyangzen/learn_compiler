# Research: sources/linux/drivers/gpu/drm/pl111/pl111_nomadik.c

## Purpose
This file performs the Nomadik STn8815 board-specific mux setup needed before the PL110-compatible LCDC can drive the CLCD path. It is intentionally small and optional so multiplatform kernels can run on non-Nomadik systems without failing probe.

## Important APIs/data structures
- `pl111_nomadik_init(struct drm_device *dev)` is the only exported function.
- `PMU_CTRL_OFFSET` selects the PMU control register.
- `PMU_CTRL_LCDNDIF` is bit 26, the mux bit used to choose CLCD mode instead of the MDIF graphics block.

## Control flow
The helper looks up a syscon regmap compatible with `stericsson,nomadik-pmu`. If lookup fails, it returns silently. If lookup succeeds, it clears `PMU_CTRL_LCDNDIF` with `regmap_update_bits()` and logs that the PMU mux is set to CLCD mode.

## Dependencies
The file depends on Linux syscon/regmap helpers, bit operations, DRM logging, and the public declaration in `pl111_nomadik.h`.

## Integration points
`pl111_drv.c` calls this during AMBA probe after generic and Versatile setup but before interrupt registration and modeset initialization. The symbol is exported with `EXPORT_SYMBOL_GPL()` so it can be linked according to the kernel configuration.

## Risks
Failure to find the PMU regmap is not considered an error, which is correct for multiplatform operation but can hide a missing Nomadik syscon node. The helper does not validate the return value from `regmap_update_bits()`, so a write failure is only visible indirectly through display malfunction.

## Test/build signals
Build coverage is gated by the Nomadik configuration path and the function declaration in the header. Runtime signal is the DRM info line `set Nomadik PMU mux to CLCD mode`; absence of that line on Nomadik hardware suggests syscon lookup did not match.

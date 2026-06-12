# Research: sources/linux/drivers/gpu/drm/gma500/psb_device.h

## Purpose
Provides the Poulsbo device header surface needed by other GMA500 files.

## Important APIs/Data Structures
Declares `extern const struct gma_clock_funcs psb_clock_funcs`, which is implemented in `psb_intel_display.c` and referenced by Poulsbo chip operations.

## Control Flow
There is no executable flow. The header only supplies a symbol declaration behind an include guard.

## Dependencies
Requires `struct gma_clock_funcs` to be visible before use by including files, typically through `psb_drv.h`/`psb_intel_drv.h`.

## Integration Points
Included by `psb_device.c`, allowing that file to set `psb_chip_ops.clock_funcs = &psb_clock_funcs`.

## Risks
Very small surface area; the main risk is include-order dependence for the `gma_clock_funcs` type.

## Test/Build Signals
Compile success verifies that the type is visible and the implementation symbol links.

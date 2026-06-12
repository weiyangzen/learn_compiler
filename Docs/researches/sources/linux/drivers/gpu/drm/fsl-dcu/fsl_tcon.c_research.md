# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_tcon.c

## Purpose
This file provides minimal support for the optional Freescale TCON block used with DCU output paths, mainly to enable or disable bypass mode.

## Important APIs/Data Structures
Public functions are `fsl_tcon_init()`, `fsl_tcon_free()`, `fsl_tcon_bypass_enable()`, and `fsl_tcon_bypass_disable()`. `fsl_tcon_regmap_config` creates a 32-bit MMIO regmap named `tcon`. `struct fsl_tcon` stores the regmap and IPG clock.

## Control Flow
Initialization parses the `fsl,tcon` phandle from the parent device tree node. If absent, TCON is optional and `NULL` is returned. If present, it allocates state, maps the first address resource, initializes regmap, gets the `ipg` clock, enables it, drops the OF node reference, and reports bypass usage. Bypass functions update `FSL_TCON_CTRL1_TCON_BYPASS` in `FSL_TCON_CTRL1`. Free disables and releases the clock.

## Dependencies
It depends on OF address parsing, clocks, devm MMIO mapping, regmap, and platform device resource formats.

## Integration Points
The fsl-dcu platform probe calls `fsl_tcon_init()`. Encoder creation and resume call `fsl_tcon_bypass_enable()` when a TCON exists. The helper is isolated enough that the DCU driver can operate without it.

## Risks
Initialization returns `NULL` for both absence and failure after logging, so callers cannot distinguish optional hardware from a broken TCON setup. `fsl_tcon_free()` assumes a non-NULL initialized object and is not called by the listed remove path. Clock lifetime mixes devm allocation for the object with manual clock put.

## Test/Build Signals
Runtime signals are successful DCU probe with and without an `fsl,tcon` phandle, visible bypass-mode log on TCON systems, and stable resume with bypass re-enabled. Build signal is linkage with fsl-dcu driver when TCON support is compiled.

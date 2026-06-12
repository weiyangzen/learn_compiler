# Research: sources/linux/drivers/clk/mxs/Makefile

## Purpose
Build manifest for Freescale MXS clock support, separating reusable clock primitives from SoC-specific i.MX23 and i.MX28 clock-tree initializers.

## Important APIs/Data Structures
- `obj-y += clk.o clk-pll.o clk-ref.o clk-div.o clk-frac.o clk-ssp.o` always builds the shared MXS clock helpers.
- `obj-$(CONFIG_SOC_IMX23) += clk-imx23.o` adds the i.MX23 clock-tree description.
- `obj-$(CONFIG_SOC_IMX28) += clk-imx28.o` adds the i.MX28 clock-tree description.

## Control Flow
There is no runtime control flow. Kbuild selects which objects participate in the final kernel based on the SoC configuration symbols.

## Dependencies
The two SoC objects depend on the helper objects in the same directory, because they instantiate clocks through the `mxs_clk_*()` constructor layer.

## Integration Points
This file is the build-time bridge between SoC selection and the MXS clock providers that are discovered later by `CLK_OF_DECLARE()` in the SoC-specific source files.

## Risks
If the helper object list and the SoC object list drift apart, a configuration can compile the clock tree without the constructor implementations it expects. Because the directory is split between always-built and conditional objects, configuration coverage matters.

## Test/Build Signals
Useful coverage includes `CONFIG_SOC_IMX23=y` and `CONFIG_SOC_IMX28=y` builds to ensure both clock trees link against the shared helper objects.

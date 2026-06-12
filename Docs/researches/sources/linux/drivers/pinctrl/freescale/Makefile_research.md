# Research: sources/linux/drivers/pinctrl/freescale/Makefile

## Purpose

This Makefile maps Freescale/NXP pinctrl Kconfig symbols to object files. It wires shared core objects and SoC-specific table/probe objects into the kernel build.

## Important APIs/Data Structures

The key entries for this work item are `pinctrl-imx.o`, `pinctrl-imx-scmi.o`, `pinctrl-imx1-core.o`, `pinctrl-imx1.o`, `pinctrl-imx27.o`, `pinctrl-imx25.o`, `pinctrl-imx35.o`, `pinctrl-mxs.o`, `pinctrl-imx23.o`, and `pinctrl-imx28.o`.

## Control Flow

There is no runtime control flow. Build flow is driven by `obj-$(CONFIG_...)`: when a config symbol is enabled, the corresponding object is added to the driver directory build.

## Dependencies

This file depends on Kconfig ensuring shared objects are selected before SoC-specific objects need their symbols. For example, `CONFIG_PINCTRL_IMX25` selects `PINCTRL_IMX`, and `CONFIG_PINCTRL_IMX1`/`IMX27` select `PINCTRL_IMX1_CORE`.

## Integration Points

The Makefile is the build integration point between Kconfig and the C source files. It also lists objects outside this work item, showing that the shared i.MX and MXS cores support many SoC table files.

## Risks

If Kconfig and Makefile entries drift, a SoC driver can compile without its common core or a selected option can produce no object. Duplicate mapping of `CONFIG_PINCTRL_IMX6Q` to both `pinctrl-imx6q.o` and `pinctrl-imx6dl.o` is intentional-looking but should remain aligned with source availability.

## Test/Build Signals

Build signals are object inclusion under the relevant configs and successful link resolution for shared probe symbols. Directory-level compile-test builds are the main validation for this file.

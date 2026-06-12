# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx23.c

## Purpose

This file provides the i.MX23-specific pin table and platform-driver glue for the MXS pinctrl core.

## Important APIs/Data Structures

`enum imx23_pin_enum` lists the i.MX23 pins. `imx23_pins` exposes them as `pinctrl_pin_desc` entries with the MXS pin macro. `imx23_regs` defines controller register block offsets for mux select, drive, and pull registers. `imx23_pinctrl_data` combines register offsets and pin descriptors for the shared MXS core.

## Control Flow

At `postcore_initcall`, the platform driver is registered. Probe for `fsl,imx23-pinctrl` calls `mxs_pinctrl_probe(pdev, &imx23_pinctrl_data)`.

## Dependencies

The file depends on the shared MXS pinctrl core and header, platform-driver APIs, OF matching, and the Kconfig/Makefile entries that build `pinctrl-mxs.o` with this SoC file.

## Integration Points

Device tree binds with `fsl,imx23-pinctrl`. The MXS core consumes `mxs_pinctrl_soc_data`, including register offsets and pin list, to provide the actual pinctrl operations.

## Risks

Most risk is table accuracy: pin enum order and descriptor names must match hardware and DT binding expectations. Register offsets are SoC-specific and any mismatch would direct mux/drive/pull writes to the wrong registers. The shared `mxs_pinctrl_probe()` behavior is outside this listed subset.

## Test/Build Signals

Build signals include `CONFIG_PINCTRL_MXS` and `CONFIG_PINCTRL_IMX23`. Runtime signals are probe success on `fsl,imx23-pinctrl`, correct pin list in debugfs, and working mux/drive/pull configuration through the MXS core.

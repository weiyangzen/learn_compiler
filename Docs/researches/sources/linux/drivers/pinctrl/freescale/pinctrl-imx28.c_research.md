# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx28.c

## Purpose

This file supplies the i.MX28-specific pin table and register offsets for the shared MXS pinctrl core.

## Important APIs/Data Structures

`enum imx28_pin_enum` lists the i.MX28 pins. `imx28_pins` exposes the pin namespace as `pinctrl_pin_desc` entries. `imx28_regs` defines MXS controller offsets: mux select at `0x100`, drive at `0x300`, and pull at `0x600`. `imx28_pinctrl_data` packages those fields for `mxs_pinctrl_probe()`.

## Control Flow

The platform driver is registered at `postcore_initcall`. Probe for `fsl,imx28-pinctrl` delegates to `mxs_pinctrl_probe(pdev, &imx28_pinctrl_data)`.

## Dependencies

The file depends on the MXS pinctrl core and header, OF matching, platform drivers, and Kconfig selecting `PINCTRL_MXS` plus `PINCTRL_IMX28`.

## Integration Points

The device-tree compatible is `fsl,imx28-pinctrl`. The shared MXS core consumes this file's register offsets and pin descriptors to implement mux, drive, and pull behavior.

## Risks

As with i.MX23, this file's correctness rests on pin table accuracy and register offset accuracy. The i.MX28 drive and pull offsets differ from i.MX23, so accidental reuse of offsets would be a serious hardware configuration bug. Behavior of `mxs_pinctrl_probe()` is outside this listed subset.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_PINCTRL_IMX28`. Runtime signals are probe success, correct pin debugfs inventory, and verified mux/drive/pull register programming through DT-selected states.

# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx35.c

## Purpose

This file provides the i.MX35 pad namespace and platform-driver wrapper for the shared modern i.MX pinctrl core. It is primarily a large SoC-specific pad descriptor table.

## Important APIs/Data Structures

`enum imx35_pads` enumerates the i.MX35 pads, including many functional pads and reserved entries. `imx35_pinctrl_pads` exposes those pads as `pinctrl_pin_desc` entries. `imx35_pinctrl_info` is the `imx_pinctrl_soc_info` passed to the common core.

## Control Flow

The driver registers at `arch_initcall`. Probe for `fsl,imx35-iomuxc` calls `imx_pinctrl_probe(pdev, &imx35_pinctrl_info)`. All DT parsing, group/function creation, mux writes, and pin config writes are handled by the common i.MX core.

## Dependencies

The file depends on `pinctrl-imx.h`, OF matching, platform-driver registration, and `CONFIG_PINCTRL_IMX35` selecting `CONFIG_PINCTRL_IMX`.

## Integration Points

The device-tree compatible is `fsl,imx35-iomuxc`. Board DT nodes provide `fsl,pins` entries using the common i.MX binding, and the static pad table supplies the pin namespace for those entries.

## Risks

The file is large and table-driven, so descriptor omissions or enum mistakes can be hard to detect until a specific board function fails. Reserved pad entries must remain aligned with hardware numbering because the common core indexes pin metadata by numeric pin ID. No special SoC flags are set, so default MMIO parsing semantics must match i.MX35 bindings.

## Test/Build Signals

Build signals require `CONFIG_PINCTRL_IMX35` and the common i.MX core. Runtime signals are successful probe on `fsl,imx35-iomuxc`, complete pin registration, correct debugfs pin names, and working mux/config states from board DT.

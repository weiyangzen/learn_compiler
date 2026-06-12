# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx27.c

## Purpose

This file provides i.MX27 pad IDs, pin descriptors, and platform-driver glue for the legacy i.MX1-family pinctrl core.

## Important APIs/Data Structures

`PAD_ID(port, pin)` and port constants `MX27_PA` through `MX27_PF` encode numeric pin IDs. `enum imx27_pads` lists the i.MX27 pad namespace. `imx27_pinctrl_pads` converts those pads into generic pin descriptors. `imx27_pinctrl_info` is the SoC descriptor passed to `imx1_pinctrl_core_probe()`.

## Control Flow

At `arch_initcall`, the platform driver registers. Probe for `fsl,imx27-iomuxc` calls `imx1_pinctrl_core_probe(pdev, &imx27_pinctrl_info)`.

## Dependencies

The file depends on `pinctrl-imx1.h`, OF matching, platform-driver APIs, and `CONFIG_PINCTRL_IMX27` selecting the legacy common core.

## Integration Points

Device tree binds with `fsl,imx27-iomuxc`. Child function/group nodes and `fsl,pins` triplets are parsed by the shared legacy core using the static i.MX27 pin table from this file.

## Risks

The main risk is static table correctness: wrong port/pin IDs or descriptor names make DT groups configure the wrong hardware pins. Because this driver uses the legacy i.MX1 core, it inherits that core's parsing and register-write risks.

## Test/Build Signals

Build signals include `CONFIG_PINCTRL_IMX27` and `CONFIG_PINCTRL_IMX1_CORE`. Runtime signals are successful controller probe, pin descriptor registration for the i.MX27 pad list, and functioning DT mux/config groups through the legacy core.

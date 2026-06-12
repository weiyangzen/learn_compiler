# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx25.c

## Purpose

This file supplies the i.MX25 pad enumeration, pin descriptor table, and platform driver that connects i.MX25 IOMUXC hardware to the shared modern i.MX pinctrl core.

## Important APIs/Data Structures

`enum imx25_pads` lists i.MX25 pads. `imx25_pinctrl_pads` maps those enum values into generic pin descriptors with `IMX_PINCTRL_PIN()`. `imx25_pinctrl_info` provides the static `imx_pinctrl_soc_info` consumed by `imx_pinctrl_probe()`.

## Control Flow

The driver registers at `arch_initcall`. Devices matching `fsl,imx25-iomuxc` call `imx25_pinctrl_probe()`, which delegates to `imx_pinctrl_probe(pdev, &imx25_pinctrl_info)`.

## Dependencies

The file depends on `pinctrl-imx.h`, OF matching, platform-driver registration, and the shared `pinctrl-imx.c` object selected by `CONFIG_PINCTRL_IMX25`.

## Integration Points

Device tree uses `fsl,imx25-iomuxc` for the controller and supplies i.MX `fsl,pins` function/group nodes parsed by the common core. The static pad table gives the common core its pin namespace.

## Risks

The file is data-heavy, so risks are missing pads or incorrect enum ordering/names. No special `imx_pinctrl_soc_info` flags are set here, so the common core treats zero mux offsets as invalid and uses the default six-cell `fsl,pins` MMIO format; that must match the i.MX25 binding.

## Test/Build Signals

Build signals require `CONFIG_PINCTRL_IMX25` selecting `CONFIG_PINCTRL_IMX`. Runtime signals are successful probe, visible i.MX25 pin names, and correct mux/config register writes from DT-selected states.

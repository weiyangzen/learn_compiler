# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx1.c

## Purpose

This file provides the i.MX1-specific pin number enumeration, pin descriptor table, device-tree match entry, and platform-driver registration that binds i.MX1 hardware to the legacy i.MX1 pinctrl core.

## Important APIs/Data Structures

`PAD_ID(port, pin)` builds numeric pin IDs from port and pin indexes. `enum imx1_pads` lists i.MX1 pad IDs across ports A-D. `imx1_pinctrl_pads` exposes these pads as `pinctrl_pin_desc` entries with `IMX_PINCTRL_PIN()`. `imx1_pinctrl_info` is the SoC descriptor passed to `imx1_pinctrl_core_probe()`.

## Control Flow

The built-in platform driver uses `builtin_platform_driver_probe()`. When a device compatible with `fsl,imx1-iomuxc` appears, `imx1_pinctrl_probe()` calls the common i.MX1 core probe with `imx1_pinctrl_info`.

## Dependencies

The file depends on `pinctrl-imx1.h`, OF platform matching, and the common legacy core implementation. It also depends on `CONFIG_PINCTRL_IMX1` selecting `CONFIG_PINCTRL_IMX1_CORE`.

## Integration Points

Device tree binds through `fsl,imx1-iomuxc`. The static pin table is consumed by `imx1_pinctrl_core_probe()`, while function/group definitions are still expected from child DT nodes parsed by the core.

## Risks

This file is mostly static data, so the main risks are incorrect port/pin IDs or missing pad descriptors. Because the driver suppresses bind attributes and is registered with the built-in probe helper, it is oriented toward built-in platform use rather than manual bind/unbind.

## Test/Build Signals

Build signals require `CONFIG_PINCTRL_IMX1` and the common core object. Runtime signals are successful probe on `fsl,imx1-iomuxc`, all listed pads visible to the pinctrl core, and DT groups resolving to these pin IDs.

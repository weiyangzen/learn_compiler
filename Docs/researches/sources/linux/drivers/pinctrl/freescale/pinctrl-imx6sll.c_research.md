# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx6sll.c

## Purpose
This file provides the i.MX6SLL pinctrl driver. It defines the i.MX6SLL pad table and registers it with the common i.MX pinctrl core.

## Important APIs/data structures
- `enum imx6sll_pads` defines i.MX6SLL pad IDs, starting with reserved and always-on/control pads before keypad, SD, EPDC, LCD, CSI, UART, and GPIO-capable pads.
- `imx6sll_pinctrl_pads[]` contains 153 `MXC_PIN()` descriptors.
- `imx6sll_pinctrl_info` sets `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx6sll-iomuxc-gpr"`.
- `imx6sll_pinctrl_of_match[]` matches `"fsl,imx6sll-iomuxc"` and stores `.data = &imx6sll_pinctrl_info`, although the probe also passes the static info directly.
- `imx6sll_pinctrl_probe()` calls `imx_pinctrl_probe()`.

## Control flow
The `arch_initcall` path registers a platform driver named `"imx6sll-pinctrl"`. When the OF compatible matches, the probe function invokes the common i.MX pinctrl probe with the i.MX6SLL table. The local file does not implement separate GPIO direction handling or custom register access.

## Dependencies
Dependencies include Linux init, I/O, module metadata, mod device table support, platform device support, pinctrl core types, and `"pinctrl-imx.h"`. The GPR path depends on the `"fsl,imx6sll-iomuxc-gpr"` compatible when required by the shared core.

## Integration points
The primary DTS compatible is `"fsl,imx6sll-iomuxc"`. The platform driver suppresses bind attributes and is intended to bind automatically. The `.data` entry in the OF table could support match-data based probing patterns, but this file still uses the explicit static SoC info in its probe.

## Risks
The redundant OF `.data` and direct static probe argument must remain consistent if this file is refactored for multiple compatibles. Static pad numbering remains the major correctness risk. Module metadata is included, but the driver uses `arch_initcall` registration rather than the `module_platform_driver()` shortcut, so lifecycle expectations should be checked when changing build mode.

## Test/build signals
Build should confirm that module metadata, pinctrl macros, and `arch_initcall` registration compile together. Runtime validation is successful probe of `"fsl,imx6sll-iomuxc"` and working pin states for EPDC/LCD, keypad, SD, and UART pads.

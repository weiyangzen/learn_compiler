# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx8mn.c

## Purpose
This file is the i.MX8MN pinctrl driver. It publishes the i.MX8M Nano pad table and SoC metadata to the shared Freescale/NXP i.MX pinctrl implementation.

## Important APIs/data structures
- `enum imx8mn_pads` defines i.MX8MN pad IDs, including boot-mode pads, GPIO1, ENET, NAND, USDHC, I2C, UART, ECSPI, SAI, SPDIF, and related IOMUXC pads.
- `imx8mn_pinctrl_pads[]` contains 149 `MXC_PIN()` descriptors.
- `imx8mn_pinctrl_info` sets `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx8mn-iomuxc-gpr"`.
- `imx8mn_pinctrl_of_match[]` matches `"fsl,imx8mn-iomuxc"` with `.data = &imx8mn_pinctrl_info` and has `MODULE_DEVICE_TABLE` metadata.
- `imx8mn_pinctrl_probe()` delegates to `imx_pinctrl_probe()`.

## Control flow
`imx8mn_pinctrl_init()` registers the platform driver at `arch_initcall`. Probe is direct: the local wrapper passes `imx8mn_pinctrl_info` to the common core, which handles all pinctrl registration and register programming.

## Dependencies
The file depends on Linux module metadata, OF support, platform-device support, pinctrl core types, and `"pinctrl-imx.h"`. The `.gpr_compatible` field introduces a dependency on the `"fsl,imx8mn-iomuxc-gpr"` companion node for GPR-backed behavior.

## Integration points
The DTS compatible string is `"fsl,imx8mn-iomuxc"`, and the platform driver is named `"imx8mn-pinctrl"`. Board pinctrl groups rely on the pad numbering and names defined in this file. Suppressed bind attributes indicate automatic, non-interactive binding.

## Risks
i.MX8MN closely resembles other i.MX8M variants but has distinct boot pads and SoC naming. Reusing i.MX8MM/i.MX8MP data can produce subtle mismatches. The OF `.data` is currently redundant with the direct probe argument, so future generalization must keep both paths consistent.

## Test/build signals
Build success should cover the module metadata, OF table, and common i.MX pinctrl API. Runtime signals are successful `"fsl,imx8mn-iomuxc"` probe and validated pin states for boot/GPIO, USDHC, ENET, serial, I2C, and audio interfaces.

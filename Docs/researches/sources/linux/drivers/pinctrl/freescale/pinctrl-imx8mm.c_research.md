# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx8mm.c

## Purpose
This file registers the i.MX8MM pin controller. It defines the i.MX8M Mini pad list and supplies GPR metadata to the shared i.MX pinctrl core.

## Important APIs/data structures
- `enum imx8mm_pads` defines i.MX8MM pad IDs, including reserved entries, GPIO1, ENET, NAND, SD/eMMC, I2C, UART, ECSPI, SAI, SPDIF, and other IOMUXC pads.
- `imx8mm_pinctrl_pads[]` contains 149 `MXC_PIN()` descriptors.
- `imx8mm_pinctrl_info` sets `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx8mm-iomuxc-gpr"`.
- `imx8mm_pinctrl_of_match[]` matches `"fsl,imx8mm-iomuxc"` with `.data = &imx8mm_pinctrl_info` and exports a module device table.
- `imx8mm_pinctrl_probe()` calls `imx_pinctrl_probe()`.

## Control flow
The platform driver is registered at `arch_initcall`. Matching `"fsl,imx8mm-iomuxc"` invokes the probe wrapper, which delegates to the common i.MX pinctrl probe with the static SoC info. Module metadata is present, but registration still follows the early initcall pattern.

## Dependencies
Dependencies include module metadata support, OF declarations, platform and pinctrl frameworks, and `"pinctrl-imx.h"`. GPR integration depends on an `"fsl,imx8mm-iomuxc-gpr"` provider when required by common code.

## Integration points
The device tree compatible is `"fsl,imx8mm-iomuxc"`, and the driver name is `"imx8mm-pinctrl"`. The OF `.data` field points to the SoC info, but the current probe passes the static structure directly. The pad names and count form the contract consumed by i.MX8MM board pin groups.

## Risks
The OF `.data` pointer can become stale if probe logic is later generalized but the table is not updated. i.MX8M-family files are similar, so copy/paste mistakes in GPR compatible strings or enum prefixes are plausible. Static table mistakes affect all DTS pin states using the affected pad.

## Test/build signals
Build coverage should compile with module support and the common i.MX pinctrl core. Runtime validation is successful probe of `"fsl,imx8mm-iomuxc"`, optional GPR lookup success, and correct pinctrl state application for GPIO, USDHC, ENET, I2C, UART, and audio pads.

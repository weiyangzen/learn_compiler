# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx6sx.c

## Purpose
This file is the i.MX6SX pinctrl platform driver. It describes the i.MX6SX pad set and registers the pad table with the shared Freescale i.MX pinctrl core.

## Important APIs/data structures
- `enum imx6sx_pads` lists i.MX6SX pin IDs, including GPIO bank pads, CSI, ENET, LCD, NAND, QSPI, SD, UART, and reserved positions.
- `imx6sx_pinctrl_pads[]` contains 171 `MXC_PIN()` descriptors.
- `imx6sx_pinctrl_info` sets `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx6sx-iomuxc-gpr"`.
- `imx6sx_pinctrl_of_match[]` matches `"fsl,imx6sx-iomuxc"`.
- `imx6sx_pinctrl_probe()` invokes `imx_pinctrl_probe()`.

## Control flow
The driver registers during `arch_initcall`. The platform bus binds an IOMUXC node with `"fsl,imx6sx-iomuxc"` to `"imx6sx-pinctrl"`, and probe delegates all common setup to `imx_pinctrl_probe()`. There is no local per-pin programming path.

## Dependencies
The file depends on the Linux platform and pinctrl frameworks, MMIO and init support, OF match tables, and the local i.MX pinctrl core header. The common core may use `"fsl,imx6sx-iomuxc-gpr"` to find companion GPR registers.

## Integration points
Device trees integrate by declaring the IOMUXC compatible string and child pinctrl groups. The pad table provides the kernel-visible pin names and count. The driver is early-registered and suppresses manual bind attributes, matching fixed SoC hardware.

## Risks
The enum contains a mixed spelling pattern near the reserve entries (`MX6Sx_` versus `MX6SX_`), so mechanical transformations or generated references could be error-prone. As with other data-only i.MX drivers, enum/table drift or an incorrect GPR compatible can cause hardware misconfiguration with little local diagnostic context.

## Test/build signals
Build coverage should include this file and the common `pinctrl-imx` core. Runtime signals are successful `"fsl,imx6sx-iomuxc"` probe and correct operation of pinctrl states for GPIO, ENET, QSPI, SD, and display-related pads.

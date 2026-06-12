# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx8mp.c

## Purpose
This file registers the i.MX8MP pin controller. It defines i.MX8M Plus pad descriptors and connects the SoC to the common i.MX pinctrl core.

## Important APIs/data structures
- `enum imx8mp_pads` lists i.MX8MP IOMUXC pad IDs, including GPIO1, ENET, NAND, USDHC, I2C, UART, ECSPI, SAI, camera/display-related, and reserved pads.
- `imx8mp_pinctrl_pads[]` contains 148 `MXC_PIN()` descriptors.
- `imx8mp_pinctrl_info` sets `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx8mp-iomuxc-gpr"`.
- `imx8mp_pinctrl_of_match[]` matches `"fsl,imx8mp-iomuxc"` with `.data = &imx8mp_pinctrl_info`.
- `imx8mp_pinctrl_probe()` calls `imx_pinctrl_probe()`.

## Control flow
The file registers `"imx8mp-pinctrl"` during `arch_initcall`. On OF match, the probe function gives the static SoC info to the common i.MX pinctrl code. The common code owns pin group parsing and register writes.

## Dependencies
Dependencies include Linux module support, OF support, platform and pinctrl frameworks, and the shared `"pinctrl-imx.h"` definitions. GPR use is linked through `"fsl,imx8mp-iomuxc-gpr"`.

## Integration points
Device trees use `"fsl,imx8mp-iomuxc"` for the IOMUXC node. The driver advertises a module OF table while also registering through an early initcall. The pad table is the integration surface for board pinctrl states across i.MX8MP peripherals.

## Risks
i.MX8MP is near other i.MX8M variants but not table-compatible; wrong variant data can break high-speed and multimedia pins. The GPR compatible must match the i.MX8MP syscon name. Because the driver has no local validation beyond array sizing, data mistakes are primarily caught by build review, DTS validation, or hardware tests.

## Test/build signals
Build coverage is successful compilation with the common Freescale i.MX pinctrl core. Runtime signals include probe of `"fsl,imx8mp-iomuxc"`, GPR availability when required, and working pinctrl states for ENET, USDHC, UART/I2C/SPI, SAI, and display/camera-related pins.

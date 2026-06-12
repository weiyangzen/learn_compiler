# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx8mq.c

## Purpose
This file provides the i.MX8MQ pinctrl platform driver. It declares the i.MX8M Quad pad set and registers it with the shared i.MX pinctrl framework.

## Important APIs/data structures
- `enum imx8mq_pads` defines i.MX8MQ pad IDs, including SNVS/PMIC-related pads, GPIO1, ENET, NAND, USDHC, I2C, UART, ECSPI, SAI, SPDIF, and other IOMUXC pads.
- `imx8mq_pinctrl_pads[]` contains 149 `MXC_PIN()` descriptors.
- `imx8mq_pinctrl_info` sets `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx8mq-iomuxc-gpr"`.
- `imx8mq_pinctrl_of_match[]` matches `"fsl,imx8mq-iomuxc"` with `.data = &imx8mq_pinctrl_info` and has module device table metadata.
- `imx8mq_pinctrl_probe()` delegates to `imx_pinctrl_probe()`.

## Control flow
`imx8mq_pinctrl_init()` registers the platform driver during `arch_initcall`. Matching an i.MX8MQ IOMUXC node calls the local probe wrapper, which passes `imx8mq_pinctrl_info` to the common core.

## Dependencies
The file uses Linux init, I/O, module, mod device table, platform, and pinctrl infrastructure. It depends on `"pinctrl-imx.h"` for the `MXC_PIN()` macro, SoC info structure, and common probe API. GPR lookup is keyed by `"fsl,imx8mq-iomuxc-gpr"`.

## Integration points
The primary integration point is the `"fsl,imx8mq-iomuxc"` device tree compatible. The driver name is `"imx8mq-pinctrl"`, bind attributes are suppressed, and board pinctrl states rely on the pad names in `imx8mq_pinctrl_pads[]`.

## Risks
The i.MX8MQ table includes early SNVS/PMIC pads before the GPIO range, so numbering assumptions copied from other i.MX8M variants are risky. The OF `.data` field is not used by the current probe path, but it should remain correct for consistency. Incorrect GPR naming can break pad behavior that depends on IOMUXC GPRs.

## Test/build signals
Build coverage should compile this file with the common i.MX pinctrl implementation and module metadata enabled. Runtime validation should include successful probe, representative pinmux application for PMIC/GPIO, USDHC, ENET, serial, and audio pads, and no GPR lookup failures when GPR-backed settings are used.

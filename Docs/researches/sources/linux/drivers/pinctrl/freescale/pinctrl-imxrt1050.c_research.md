# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imxrt1050.c

## Purpose
This file supplies the NXP/Freescale i.MXRT1050 pin controller description to the shared i.MX pinctrl core. It is a SoC table driver: it names every pad exposed by the RT1050 IOMUXC block and registers a platform driver for the `fsl,imxrt1050-iomuxc` device tree compatible.

## Important APIs/Data Structures
The `enum imxrt1050_pads` defines stable Linux pin numbers for reserve pads, EMC pads, AD_B0/AD_B1 pads, B0/B1 pads, and SD_B0/SD_B1 pads. `imxrt1050_pinctrl_pads[]` converts those enum constants into `struct pinctrl_pin_desc` entries with `IMX_PINCTRL_PIN()`. `imxrt1050_pinctrl_info` is the key `struct imx_pinctrl_soc_info`; it provides `.pins`, `.npins`, and `.gpr_compatible = "fsl,imxrt1050-iomuxc-gpr"`.

## Control Flow
At `arch_initcall` time, `imxrt1050_pinctrl_init()` registers `imxrt1050_pinctrl_driver`. Device tree matching selects `imxrt1050_pinctrl_of_match`, and `imxrt1050_pinctrl_probe()` delegates all parsing, registration, pinmux, and pinconf work to `imx_pinctrl_probe(pdev, &imxrt1050_pinctrl_info)`.

## Dependencies
The file depends on Linux platform-driver, OF, and pinctrl headers plus the local shared `pinctrl-imx.h`. Runtime behavior depends on the common i.MX pinctrl implementation, device tree pin configuration data, and optional GPR syscon compatibility.

## Integration Points
It integrates with device tree through `fsl,imxrt1050-iomuxc` and with the shared i.MX core through `struct imx_pinctrl_soc_info`. Board DTS files reference the numeric pad IDs through binding macros outside this file, while the core uses these descriptors for pin names and bounds.

## Risks
The main risk is table drift: enum order and `imxrt1050_pinctrl_pads[]` order must remain identical. Missing or reordered pad entries can silently remap board pinctrl states. Because the file delegates to the common core, any RT1050-specific register-layout mismatch must be represented through `imx_pinctrl_soc_info`; this file currently only supplies pin descriptors and GPR compatibility.

## Test/Build Signals
Build coverage comes from compiling the i.MXRT1050 pinctrl object under the Freescale pinctrl Kconfig/Makefile selection. Runtime signals are successful platform binding, absence of `imx_pinctrl_probe()` errors, and correct pin names under pinctrl debugfs.

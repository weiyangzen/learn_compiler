# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imxrt1170.c

## Purpose
This file provides the i.MXRT1170 SoC-specific pin list and platform registration glue for the shared i.MX pinctrl driver. It covers RT1170 pad banks including EMC_B1, EMC_B2, AD, SD_B1, SD_B2, and display banks.

## Important APIs/Data Structures
`enum imxrt1170_pads` assigns Linux pin numbers to all supported RT1170 pads, including reserve entries. `imxrt1170_pinctrl_pads[]` maps those IDs to `struct pinctrl_pin_desc` entries through `IMX_PINCTRL_PIN()`. `imxrt1170_pinctrl_info` passes `.pins`, `.npins`, and `.gpr_compatible = "fsl,imxrt1170-iomuxc-gpr"` to the common i.MX pinctrl layer.

## Control Flow
`arch_initcall(imxrt1170_pinctrl_init)` registers the `imxrt1170-pinctrl` platform driver early in boot. OF matching on `fsl,imxrt1170-iomuxc` binds the device and `imxrt1170_pinctrl_probe()` calls `imx_pinctrl_probe()`, which performs the actual pinctrl registration and device tree pin-state parsing.

## Dependencies
The file uses kernel platform, OF, and pinctrl APIs and includes `pinctrl-imx.h` for the shared i.MX data model and probe function. It relies on the common i.MX pinctrl core to interpret the device tree pin mux/config tuples and to use the GPR compatible where needed.

## Integration Points
The public integration surface is the device tree compatible `fsl,imxrt1170-iomuxc`. The shared core consumes `imxrt1170_pinctrl_info`; board descriptions consume the pin numbering/naming indirectly through the bindings and DTS pin groups.

## Risks
This file is mostly static data, so correctness depends on preserving the hardware pad order and matching enum and descriptor array entries. RT1170 has many similarly named banks, so copy/paste mistakes in pad names or missing reserve slots could cause hard-to-diagnose muxing failures. The file has no local validation beyond array sizing.

## Test/Build Signals
Primary build signal is successful compilation of the RT1170 pinctrl driver with the Freescale pinctrl support. Runtime signals include a matched platform device, successful `imx_pinctrl_probe()`, and expected RT1170 pad names in pinctrl debug output.

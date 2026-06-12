# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx93.c

## Purpose
This file implements the NXP i.MX93 pinctrl driver. It defines i.MX93 pad descriptors, enables zero-offset handling, and advertises the i.MX93 IOMUXC GPR compatible to the shared i.MX pinctrl core.

## Important APIs/data structures
- `enum imx93_pads` defines i.MX93 IOMUXC pad IDs, including DAP/SWD pins, GPIO_IO pads, and other SoC peripheral pads.
- `imx93_pinctrl_pads[]` contains 108 `IMX_PINCTRL_PIN()` descriptors.
- `imx93_pinctrl_info` sets `.pins`, `.npins`, `.flags = ZERO_OFFSET_VALID`, and `.gpr_compatible = "fsl,imx93-iomuxc-gpr"`.
- `imx93_pinctrl_of_match[]` matches `"fsl,imx93-iomuxc"` and exports `MODULE_DEVICE_TABLE`.
- `imx93_pinctrl_probe()` delegates to `imx_pinctrl_probe()`.

## Control flow
`imx93_pinctrl_init()` registers the platform driver at `arch_initcall`. The platform bus binds an `"fsl,imx93-iomuxc"` node to `"imx93-pinctrl"`, and probe passes the static SoC info to the common i.MX pinctrl implementation.

## Dependencies
Dependencies include Linux error/init/I/O/module/mod-device-table/platform/pinctrl headers and `"pinctrl-imx.h"`. The `.gpr_compatible` field depends on an `"fsl,imx93-iomuxc-gpr"` provider for GPR-backed functions.

## Integration points
Device trees use `"fsl,imx93-iomuxc"` for the pin controller node. The common core uses `ZERO_OFFSET_VALID` for register decoding and `"fsl,imx93-iomuxc-gpr"` for companion GPR lookup. Module metadata documents the NXP author and GPL v2 license.

## Risks
i.MX93 is close to i.MX91 in table size but differs by GPR integration, so copying i.MX91 metadata would omit required GPR behavior. Zero-offset handling is required for valid first-register pads. As with other static pad-table drivers, incorrect pad IDs will only be detected by hardware behavior or pinctrl lookup failures.

## Test/build signals
Build validation should compile the file with the common i.MX pinctrl core and module metadata. Runtime validation should confirm successful probe of `"fsl,imx93-iomuxc"`, successful GPR lookup when used, and correct pin states for DAP/GPIO and multiple peripheral pads, including zero-offset cases.

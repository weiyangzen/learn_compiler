# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx91.c

## Purpose
This file registers the NXP i.MX91 pinctrl driver. It defines the i.MX91 pad namespace and marks zero register offsets as valid for the common i.MX pinctrl core.

## Important APIs/data structures
- `enum imx91_pads` defines pad IDs for DAP/JTAG/SWD pins, GPIO_IO pins, and other i.MX91 IOMUXC pads.
- `imx91_pinctrl_pads[]` contains 108 `IMX_PINCTRL_PIN()` descriptors.
- `imx91_pinctrl_info` sets `.pins`, `.npins`, and `.flags = ZERO_OFFSET_VALID`.
- `imx91_pinctrl_of_match[]` matches `"fsl,imx91-iomuxc"` and exports `MODULE_DEVICE_TABLE`.
- `imx91_pinctrl_probe()` calls `imx_pinctrl_probe()`.

## Control flow
The driver registers at `arch_initcall` with name `"imx91-pinctrl"`. When the platform bus matches an `"fsl,imx91-iomuxc"` node, probe passes the i.MX91 SoC info to the shared i.MX pinctrl code. There is no local GPIO direction callback or SCU IPC path.

## Dependencies
The file depends on Linux init, module, mod device table, platform, and pinctrl headers plus `"pinctrl-imx.h"`. It relies on the common core understanding `IMX_PINCTRL_PIN()` descriptors and `ZERO_OFFSET_VALID`.

## Integration points
Device trees integrate through `"fsl,imx91-iomuxc"`. The zero-offset flag is part of the contract with the common core for i.MX91 register decoding. Module metadata identifies the author, description, and GPL license.

## Risks
i.MX91 is a newer, compact table compared with older i.MX families, and incorrect assumptions from i.MX93 or i.MX8M tables could misnumber pads. Because zero offsets are valid, any common-core logic that treats zero as absent would break first-register pads. The file has no `.gpr_compatible`, so features requiring GPR handling would need explicit future extension.

## Test/build signals
Build should confirm that `IMX_PINCTRL_PIN()` and `ZERO_OFFSET_VALID` are available in the common header. Runtime signals are successful probe of `"fsl,imx91-iomuxc"` and correct pinctrl state application for DAP/GPIO and representative peripheral pads, including any pad whose register offset is zero.

# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx7d.c

## Purpose
This driver supports i.MX7D pinctrl registration for both the main IOMUXC block and the low-power state retention (LPSR) IOMUXC block. It selects the correct pad table through OF match data.

## Important APIs/data structures
- `enum imx7d_pads` defines the main i.MX7D pad IDs for GPIO, EPDC, LCD, CSI, ENET, UART, SD, NAND, and other blocks.
- `imx7d_pinctrl_pads[]` describes the main block, while `imx7d_lpsr_pinctrl_pads[]` describes the LPSR subset; the file has 163 `MXC_PIN()` descriptors total.
- `imx7d_pinctrl_info` sets `.gpr_compatible = "fsl,imx7d-iomuxc-gpr"`.
- `imx7d_lpsr_pinctrl_info` sets `.flags = ZERO_OFFSET_VALID`.
- `imx7d_pinctrl_of_match[]` maps `"fsl,imx7d-iomuxc"` and `"fsl,imx7d-iomuxc-lpsr"` to their respective SoC info structures.

## Control flow
`arch_initcall(imx7d_pinctrl_init)` registers `"imx7d-pinctrl"`. Probe retrieves match data with `of_device_get_match_data()`, fails with `-ENODEV` if absent, and delegates to `imx_pinctrl_probe()` with the selected main or LPSR metadata.

## Dependencies
The file uses Linux OF, platform, pinctrl, MMIO, and init infrastructure plus the shared `"pinctrl-imx.h"` API. Main IOMUXC integration may require a `"fsl,imx7d-iomuxc-gpr"` provider. LPSR integration depends on common-core support for zero register offsets.

## Integration points
Device tree nodes integrate through `"fsl,imx7d-iomuxc"` and `"fsl,imx7d-iomuxc-lpsr"`. Both route through the same platform driver but differ in pad table, flags, and GPR use. Child pinctrl groups are consumed by the shared i.MX core.

## Risks
The main and LPSR blocks are easy to confuse because they share the same driver and probe path. A missing or wrong OF `.data` pointer prevents probe or selects the wrong register semantics. The `ZERO_OFFSET_VALID` flag is critical for LPSR pads, where offset zero can be a real register rather than a sentinel.

## Test/build signals
Compile coverage should include this file and the shared i.MX pinctrl core with OF match-data support. Runtime signals are successful probe of both main and LPSR nodes, GPR resolution for the main block when needed, and valid pinctrl state application for LPSR pads with zero offsets.

# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx8dxl.c

## Purpose
This file registers the i.MX8DXL pin controller, which uses the i.MX System Controller Unit (SCU) path instead of direct classic IOMUXC-only programming. It lists SCU pad identifiers and initializes IPC before common pinctrl probe.

## Important APIs/data structures
- The file includes `<dt-bindings/pinctrl/pads-imx8dxl.h>` and uses those constants directly.
- `imx8dxl_pinctrl_pads[]` contains 136 `IMX_PINCTRL_PIN()` descriptors for PCIe, USB, eMMC, SD, Ethernet, MIPI, LVDS, ADC, FlexCAN, and other i.MX8DXL pads.
- `imx8dxl_pinctrl_info` sets `.pins`, `.npins`, and `.flags = IMX_USE_SCU`.
- `imx8dxl_pinctrl_of_match[]` matches `"fsl,imx8dxl-iomuxc"` and is exported with `MODULE_DEVICE_TABLE`.
- `imx8dxl_pinctrl_probe()` calls `imx_pinctrl_sc_ipc_init()` before `imx_pinctrl_probe()`.

## Control flow
`imx8dxl_pinctrl_init()` registers the platform driver at `arch_initcall`. Probe first initializes SCU IPC through `imx_pinctrl_sc_ipc_init(pdev)`; any nonzero return aborts probing. Only after IPC is ready does the driver register the pin controller through the common i.MX pinctrl probe.

## Dependencies
The driver depends on the i.MX SCU firmware API header, the i.MX8DXL DT pad binding header, platform and pinctrl frameworks, and `"pinctrl-imx.h"`. The `IMX_USE_SCU` flag and IPC initialization mean runtime success depends on available SCU firmware communication.

## Integration points
Device trees bind through `"fsl,imx8dxl-iomuxc"`. The platform driver name is also `"fsl,imx8dxl-iomuxc"`, unlike many older files that use an `imx*-pinctrl` name. The shared core must route pin configuration through SCU-aware logic because `.flags` includes `IMX_USE_SCU`.

## Risks
Probe can fail before pinctrl registration if SCU IPC is unavailable or not initialized in boot order. Pad definitions come from a DT binding header rather than a local enum, so header/source consistency is the critical data contract. SCU-controlled pads can have permission or ownership constraints not visible in this file.

## Test/build signals
Build signals include successful inclusion of `pads-imx8dxl.h`, SCU firmware headers, and common i.MX pinctrl SCU APIs. Runtime signals are successful `imx_pinctrl_sc_ipc_init()`, probe of `"fsl,imx8dxl-iomuxc"`, and working pin configuration requests for SCU-managed peripherals.

# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx8qxp.c

## Purpose
This file registers the i.MX8QXP pin controller. It uses SCU pad constants from a DT binding header and initializes SCU IPC before handing control to the shared i.MX pinctrl implementation.

## Important APIs/data structures
- The file includes `<dt-bindings/pinctrl/pads-imx8qxp.h>`.
- `imx8qxp_pinctrl_pads[]` contains 174 `IMX_PINCTRL_PIN()` descriptors for PCIe, USB, eMMC, SD, Ethernet, MIPI, CSI, LVDS, ADC, FlexCAN, UART, SPI, I2C, and control pads.
- `imx8qxp_pinctrl_info` sets `.pins`, `.npins`, and `.flags = IMX_USE_SCU`.
- `imx8qxp_pinctrl_of_match[]` matches `"fsl,imx8qxp-iomuxc"` and has `MODULE_DEVICE_TABLE` metadata.
- `imx8qxp_pinctrl_probe()` performs `imx_pinctrl_sc_ipc_init()` then calls `imx_pinctrl_probe()`.

## Control flow
At `arch_initcall`, `"imx8qxp-pinctrl"` is registered. Probe aborts early if SCU IPC initialization fails. If IPC succeeds, `imx_pinctrl_probe()` registers the pinctrl device using the SCU-enabled pad table.

## Dependencies
Dependencies include the i.MX SCU firmware interface, the i.MX8QXP pad binding header, Linux OF/module/platform/pinctrl support, MMIO headers, and the shared `"pinctrl-imx.h"` code. SCU firmware availability is mandatory for runtime configuration.

## Integration points
The device tree compatible is `"fsl,imx8qxp-iomuxc"`. DTS pin IDs must match the constants from `pads-imx8qxp.h`. The common core detects `IMX_USE_SCU` and routes configuration through SCU-aware logic.

## Risks
The driver is sensitive to boot ordering and firmware readiness because SCU IPC is required before pinctrl registration. Pad ownership or resource restrictions enforced by SCU can cause configuration failures outside this file's local logic. The binding header is an external data contract for every pad descriptor.

## Test/build signals
Build should confirm availability of `pads-imx8qxp.h`, SCU headers, and the common SCU pinctrl helpers. Runtime validation should include successful SCU IPC setup, successful probe, and pin configuration for multiple SCU-managed peripherals such as SD/eMMC, UART/I2C/SPI, Ethernet, and MIPI/CSI-related pads.

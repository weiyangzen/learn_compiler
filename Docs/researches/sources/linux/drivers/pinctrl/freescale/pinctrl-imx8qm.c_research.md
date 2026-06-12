# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx8qm.c

## Purpose
This file registers the i.MX8QM pin controller using SCU-managed pad identifiers. It provides the i.MX8QM pad inventory and initializes System Controller IPC before delegating to the shared i.MX pinctrl core.

## Important APIs/data structures
- The file includes `<dt-bindings/pinctrl/pads-imx8qm.h>` and uses binding constants rather than a local enum.
- `imx8qm_pinctrl_pads[]` contains 269 `IMX_PINCTRL_PIN()` descriptors for SIM, M4 cores, GPT, DMA, FlexCAN, UART, SPI, I2C, Ethernet, display, audio, camera, SD/eMMC, USB, and companion control pads.
- `imx8qm_pinctrl_info` sets `.pins`, `.npins`, and `.flags = IMX_USE_SCU`.
- `imx8qm_pinctrl_of_match[]` matches `"fsl,imx8qm-iomuxc"` and exports a module device table.
- `imx8qm_pinctrl_probe()` calls `imx_pinctrl_sc_ipc_init()` before `imx_pinctrl_probe()`.

## Control flow
The platform driver is registered by `arch_initcall`. Probe first establishes SCU IPC; if that fails, probe exits with the SCU error. On success, the shared pinctrl core registers the controller using the SCU-aware SoC info.

## Dependencies
The driver depends on the i.MX SCU firmware interface, the i.MX8QM pad binding header, Linux platform and pinctrl frameworks, OF support, and `"pinctrl-imx.h"`. The `IMX_USE_SCU` flag requires common-core SCU handling rather than ordinary MMIO-only pin writes.

## Integration points
Device trees integrate through `"fsl,imx8qm-iomuxc"`. The platform driver name is `"imx8qm-pinctrl"`. Pin IDs are shared with the DT binding header, so DTS pin configuration and this driver must be updated together.

## Risks
SCU IPC availability and pad ownership are central runtime risks; pinctrl cannot probe if `imx_pinctrl_sc_ipc_init()` fails. The large 269-pad binding-derived table has broad hardware coverage, so missing a pad affects many subsystems. Header constant changes can break source compilation or silently alter pin IDs if not coordinated.

## Test/build signals
Build coverage should verify the SCU firmware header, `pads-imx8qm.h`, and common pinctrl SCU APIs. Runtime signals include successful SCU IPC initialization, probe of `"fsl,imx8qm-iomuxc"`, and working SCU-mediated pin configuration for several domains such as UART/I2C, Ethernet, display, and SD/eMMC.

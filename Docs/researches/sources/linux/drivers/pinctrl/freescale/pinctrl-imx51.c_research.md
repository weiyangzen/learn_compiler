# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx51.c

## Purpose
This file is the i.MX51-specific pinctrl driver. It enumerates the i.MX51 pad list and registers it with the shared i.MX pinctrl core so device tree pinmux and pad-control data can configure the IOMUXC block.

## Important APIs/data structures
- `enum imx51_pads` assigns numeric identifiers to i.MX51 pads, including reserved holes and broad peripheral coverage for EIM, NANDF, SD, CSI, UART, USB, keypad, display, and GPIO pads.
- `imx51_pinctrl_pads[]` contains 367 `MXC_PIN()` descriptors, making this one of the larger classic MMIO pad tables in the researched set.
- `imx51_pinctrl_info` supplies `.pins = imx51_pinctrl_pads` and `.npins = ARRAY_SIZE(imx51_pinctrl_pads)` to the common core. It does not define a `.gpr_compatible` field in this file.
- `imx51_pinctrl_of_match[]` matches `"fsl,imx51-iomuxc"`.
- `imx51_pinctrl_probe()` calls `imx_pinctrl_probe()` with the static SoC info.

## Control flow
`imx51_pinctrl_init()` is registered with `arch_initcall`, so the platform driver is installed early. When an `"fsl,imx51-iomuxc"` platform device appears, the probe function passes the static pin table into the shared i.MX pinctrl implementation. All mux parsing, register mapping, and pinctrl registration happen in the common code.

## Dependencies
The file includes Linux error, init, I/O, platform, and pinctrl headers plus `"pinctrl-imx.h"`. It relies on the common i.MX pinctrl core for register access and device tree parsing. Unlike several neighboring i.MX5/i.MX6 drivers, this file has no explicit GPR syscon dependency.

## Integration points
The main integration contract is the device tree compatible `"fsl,imx51-iomuxc"`. Board DTS pin groups must reference pad IDs and register encodings expected by the common i.MX pinctrl binding. The platform driver is named `"imx51-pinctrl"` and has `.suppress_bind_attrs = true`, matching the early fixed-hardware use case.

## Risks
The 367-entry table increases maintenance risk: enum values, reserved slots, and `MXC_PIN()` entries must remain aligned with the hardware manual and binding data. Since no match `.data` is used, accidental reuse of this compatible for a different i.MX51-like IOMUXC would still force the same static table. Build failures are likely if shared macro or struct definitions in `"pinctrl-imx.h"` drift.

## Test/build signals
Build coverage should compile this file together with the common Freescale i.MX pinctrl support. Runtime confidence comes from successful probe of an i.MX51 IOMUXC node and exercising several unrelated pin groups, especially from high and low parts of the large pad table, to catch numbering drift.

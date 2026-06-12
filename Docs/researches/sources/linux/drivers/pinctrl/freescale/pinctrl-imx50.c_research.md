# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx50.c

## Purpose
This file provides the Freescale i.MX50 IOMUXC pinctrl platform driver. It describes the i.MX50 pad namespace and hands the SoC-specific pin table to the shared i.MX pinctrl core so device tree pin groups can select mux modes and pad configuration registers.

## Important APIs/data structures
- `enum imx50_pads` defines stable pin numbers for i.MX50 pads, including reserved indices and functional pads such as keypad, I2C, EIM, SD, LCD, CSI, UART, and GPIO-capable pads.
- `imx50_pinctrl_pads[]` contains 179 `MXC_PIN()` descriptors. Each descriptor binds an enum value to a string name exported to the pinctrl core.
- `imx50_pinctrl_info` is the `struct imx_pinctrl_soc_info` instance with `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx50-iomuxc-gpr"`.
- `imx50_pinctrl_of_match[]` matches the device tree compatible string `"fsl,imx50-iomuxc"`.
- `imx50_pinctrl_probe()` delegates to `imx_pinctrl_probe(pdev, &imx50_pinctrl_info)`.

## Control flow
At `arch_initcall` time, `imx50_pinctrl_init()` registers `imx50_pinctrl_driver`. The platform bus matches nodes with `"fsl,imx50-iomuxc"`, calls `imx50_pinctrl_probe()`, and the shared i.MX core consumes `imx50_pinctrl_info` to register the pin controller and parse pin configuration data. The driver has no local remove path or runtime control flow beyond core registration.

## Dependencies
The driver depends on Linux platform-device and pinctrl infrastructure, basic MMIO headers, OF match tables through `mod_devicetable.h`, and the local `"pinctrl-imx.h"` core API. Its GPR link depends on a syscon-compatible node named by `"fsl,imx50-iomuxc-gpr"` when board data uses GPR-backed input select or pad features.

## Integration points
Device trees integrate through the `"fsl,imx50-iomuxc"` compatible and pin configuration nodes parsed by the shared i.MX pinctrl code. The `.gpr_compatible` value connects this IOMUXC instance to the i.MX50 IOMUXC GPR block. The driver name is `"imx50-pinctrl"` and bind attributes are suppressed, so it is intended as an early, board-described system driver rather than a manually rebound device.

## Risks
The large hand-maintained enum/table pairing is sensitive to off-by-one errors because reserved pads preserve hardware numbering. Wrong pad names or indices would silently route device tree pin groups to the wrong hardware pin. Missing or incorrect GPR compatibility can break features that require IOMUXC general-purpose registers. Because probing delegates entirely to the common core, most runtime failures will surface from bad resource mapping, invalid pin data, or malformed device tree pin groups.

## Test/build signals
Useful build coverage is compiling this file with the Freescale i.MX pinctrl core and an ARM i.MX configuration that includes i.MX50 support. Runtime signals are successful early `arch_initcall` registration, successful probe of an `"fsl,imx50-iomuxc"` node, and functional peripheral pin groups using the 179 declared pads without pinctrl lookup errors.

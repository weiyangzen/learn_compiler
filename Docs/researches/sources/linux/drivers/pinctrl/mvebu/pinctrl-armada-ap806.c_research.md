# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-armada-ap806.c

## Purpose

This file describes the Armada AP806 pin controller for the shared MVEBU pinctrl core. It covers MPP pins 0-19 and exposes AP806 functions such as GPIO, SDIO, SPI0, I2C0, UART0, and UART1 through a built-in platform driver named `armada-ap806-pinctrl`.

## Important APIs/data structures

- `armada_ap806_mpp_modes[]` defines one `MPP_MODE()` entry per MPP pin.
- `armada_ap806_pinctrl_info` is the SoC info block filled during probe.
- `armada_ap806_pinctrl_of_match[]` matches `marvell,ap806-pinctrl`.
- `armada_ap806_mpp_controls[]` defines one unnamed MPP 0-19 range using `mvebu_regmap_mpp_ctrl`.
- `armada_ap806_mpp_gpio_ranges[]` exposes all 20 MPPs as GPIO-capable pins.
- `armada_ap806_pinctrl_probe()` validates that the device has a parent syscon-style device and calls `mvebu_pinctrl_simple_regmap_probe()`.

## Control flow

On probe, the driver requires `pdev->dev.parent`; without it, it returns `-ENODEV`. It fills the AP806 SoC info with no variant mask, a single regmap-backed control range, one GPIO range, and the static mode table. The SoC info is stored in platform data, then `mvebu_pinctrl_simple_regmap_probe()` obtains a regmap from the parent node, assigns offset zero to each control, and invokes the MVEBU core registration path.

## Dependencies

The file depends on platform-device, OF, pinctrl, and the MVEBU core. Unlike older MVEBU files that directly map MMIO resources, AP806 depends on the parent node being convertible to a syscon regmap through `syscon_node_to_regmap()` in the shared helper.

## Integration points

The primary DT integration point is `marvell,ap806-pinctrl` as a child of the syscon device containing the MPP registers. Consumers select functions and pins through the shared MVEBU `marvell,function` and `marvell,pins` parser. GPIO integration is via a single `mvebu-gpio` range covering pins 0-19.

## Risks

The mode table includes only 20 pins and assumes the regmap offset is zero. Moving registers within the parent syscon or describing the pinctrl node without a parent will break probe. Some subnames are descriptive only; the pinctrl core matches by function name, so duplicate function names across pins are intentional and must remain consistent.

## Test/build signals

Build signals include successful compilation against `mvebu_regmap_mpp_ctrl` and `mvebu_pinctrl_simple_regmap_probe()`. Runtime signals include a non-NULL parent device, successful parent regmap lookup, creation of groups `mpp0` through `mpp19`, registration of one GPIO range, and working DT mux selections for SDIO, SPI0, I2C0, UART0, and UART1.

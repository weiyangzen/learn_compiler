# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx1.h

## Purpose

This header defines the data model for legacy i.MX1-family pinctrl drivers. It is shared by the i.MX1/i.MX27 SoC files and the `pinctrl-imx1-core.c` implementation.

## Important APIs/Data Structures

`struct imx1_pin` stores a pin ID, mux ID, and config value. `struct imx1_pin_group` stores a group name, raw pin ID array, pin array, and count. `struct imx1_pmx_func` stores a function name and the group names it can use. `struct imx1_pinctrl_soc_info` stores the SoC pin descriptors and dynamically parsed functions/groups.

`IMX_PINCTRL_PIN(pin)` creates named pin descriptors, and `imx1_pinctrl_core_probe()` is the shared probe entry point.

## Control Flow

This header has no runtime control flow. It defines the objects allocated and populated by the legacy core during DT parsing and then read by pinctrl callbacks.

## Dependencies

It depends on public pinctrl descriptors and platform devices supplied by includers. The common core expects OF `fsl,pins` data to fill the dynamic group/function arrays.

## Integration Points

SoC files provide static `pinctrl_pin_desc` arrays and call `imx1_pinctrl_core_probe()`. The core fills the function and group arrays inside `imx1_pinctrl_soc_info` from device tree.

## Risks

The SoC info object is mutable at probe time: functions and groups are populated into it, so static global instances must not be shared unsafely across multiple devices. Group names are raw DT node-name pointers, so their lifetime is tied to the OF node lifetime.

## Test/Build Signals

Build validation should cover both `pinctrl-imx1.c` and `pinctrl-imx27.c`. Runtime validation should confirm parsed functions/groups match DT and that pin IDs resolve through the static pin descriptor table.

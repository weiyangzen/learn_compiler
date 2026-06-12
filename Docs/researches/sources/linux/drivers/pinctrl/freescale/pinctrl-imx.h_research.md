# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx.h

## Purpose

This header defines the shared data contract for modern i.MX pinctrl drivers. It is used by the common i.MX core, SoC-specific pin table files, and optional SCU/SCMI-adjacent support code.

## Important APIs/Data Structures

`struct imx_pin_mmio` stores mux mode, select-input register/value, and pad config. `struct imx_pin_scu` stores SCU mux/config data. `struct imx_pin` carries a pin ID and either MMIO or SCU config. `struct imx_pin_reg` maps pin IDs to mux/config register offsets. `struct imx_pinctrl` is runtime driver state. `struct imx_pinctrl_soc_info` is the SoC descriptor with pins, flags, optional GPR compatible, callbacks, mux mask/shift, and parse hooks.

Important macros include `SHARE_MUX_CONF_REG`, `ZERO_OFFSET_VALID`, `IMX_USE_SCU`, `NO_MUX`, `NO_PAD`, `IMX_PINCTRL_PIN`, `PAD_CTL_MASK`, `IMX_MUX_MASK`, and `IOMUXC_CONFIG_SION`.

## Control Flow

This header does not execute code. It shapes probe flow by telling `imx_pinctrl_probe()` how to parse pins and whether to use MMIO or SCU callbacks.

## Dependencies

It depends on public pinmux types, platform devices, pinctrl devices, GPIO ranges, and bit macros supplied by kernel headers. The declared SCU helpers require another implementation when `IMX_USE_SCU` SoC data is used.

## Integration Points

SoC table files provide `imx_pinctrl_soc_info` instances and call `imx_pinctrl_probe()`. The common core exports `imx_pmx_ops` and `imx_pinctrl_pm_ops` for reuse in platform drivers.

## Risks

Flag combinations must match hardware and DT binding format. `NO_MUX` and `NO_PAD` are zero, but zero can also be a valid offset when `ZERO_OFFSET_VALID` is set, so parser behavior depends on the SoC descriptor. Function pointer fields must be populated for SCU paths.

## Test/Build Signals

Build signals are successful compilation of all SoC files that include this header and link resolution for declared SCU/common helpers. Runtime signals are correct decoding of `fsl,pins` cells under each flag combination.

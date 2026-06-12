# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx8ulp.c

## Purpose
This file implements the i.MX8ULP IOMUXC1 pinctrl driver. It supports a shared mux/config register layout and supplies a GPIO direction callback to toggle input/output enable bits.

## Important APIs/data structures
- `enum imx8ulp_pads` defines port-based pad IDs beginning with `IMX8ULP_PAD_PTD*` and continuing through additional IOMUXC1 pads.
- `imx8ulp_pinctrl_pads[]` contains 96 `IMX_PINCTRL_PIN()` descriptors.
- `BM_OBE_ENABLED`, `BM_IBE_ENABLED`, `BM_MUX_MODE`, and `BP_MUX_MODE` define register fields for output enable, input enable, mux mode mask, and mux mode shift.
- `imx8ulp_pmx_gpio_set_direction()` updates `BM_IBE_ENABLED` or `BM_OBE_ENABLED` in a pad's mux register after validating that `mux_reg` is present.
- `imx8ulp_pinctrl_info` sets `ZERO_OFFSET_VALID | SHARE_MUX_CONF_REG`, `.gpio_set_direction`, `.mux_mask`, and `.mux_shift`.

## Control flow
`imx8ulp_pinctrl_init()` registers `"imx8ulp-pinctrl"` at `arch_initcall`. Probe for `"fsl,imx8ulp-iomuxc1"` delegates to `imx_pinctrl_probe()`. During GPIO direction changes, the shared core calls the local direction callback, which performs a read-modify-write on the mux register.

## Dependencies
The file depends on Linux MMIO helpers, module and OF metadata, platform-device support, pinctrl core structures, and `"pinctrl-imx.h"`. It requires common-core support for shared mux/config registers, zero offsets, and per-SoC GPIO direction callbacks.

## Integration points
The compatible string is `"fsl,imx8ulp-iomuxc1"`. The `imx_pinctrl_soc_info` flags and callback integrate this SoC's shared-register format with the common pinctrl and GPIO paths. Module device table metadata is present for OF autoload-style matching.

## Risks
Incorrect masks or shifts can corrupt mux fields while changing GPIO direction. Pins without a valid `mux_reg` return `-EINVAL` from the direction callback, so unsupported GPIO usage must be caught by board data or caller handling. `ZERO_OFFSET_VALID` is essential because offset zero is a legitimate register.

## Test/build signals
Build signals include successful compilation of callback signatures and shared-register fields. Runtime validation should verify probe of `"fsl,imx8ulp-iomuxc1"`, mux selection through `BM_MUX_MODE`, and GPIO input/output transitions that set the expected enable bit without modifying unrelated fields.

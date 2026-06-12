# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx7ulp.c

## Purpose
This file implements the i.MX7ULP IOMUXC1 pinctrl driver. In addition to publishing the pad table, it supplies SoC-specific handling for shared mux/config registers and GPIO input/output enable bits.

## Important APIs/data structures
- `enum imx7ulp_pads` defines port-based pad IDs such as `IMX7ULP_PAD_PTC*`, reserved holes, and later ports used by IOMUXC1.
- `imx7ulp_pinctrl_pads[]` contains 116 `IMX_PINCTRL_PIN()` descriptors.
- Bit definitions `BM_OBE_ENABLED`, `BM_IBE_ENABLED`, `BM_MUX_MODE`, and `BP_MUX_MODE` describe the output enable, input enable, mux mask, and mux shift fields in the shared register format.
- `imx7ulp_pmx_gpio_set_direction()` reads a pad mux register, toggles input/output enable bits according to the requested GPIO direction, and writes the register back.
- `imx7ulp_pinctrl_info` uses `ZERO_OFFSET_VALID | SHARE_MUX_CONF_REG`, installs `.gpio_set_direction`, and sets `.mux_mask`/`.mux_shift`.

## Control flow
The driver registers at `arch_initcall`. On an `"fsl,imx7ulp-iomuxc1"` match, probe calls `imx_pinctrl_probe()` with `imx7ulp_pinctrl_info`. Later, when the common pinctrl/GPIO path needs to set GPIO direction, it calls `imx7ulp_pmx_gpio_set_direction()`, which uses `pinctrl_dev_get_drvdata()` to reach the common `struct imx_pinctrl`, validates `mux_reg`, and updates the shared mux/config register.

## Dependencies
The file depends on Linux MMIO helpers `readl()`/`writel()`, pinctrl GPIO range types, platform-device registration, and the shared i.MX pinctrl core. It relies on `"pinctrl-imx.h"` definitions for `struct imx_pinctrl`, `struct imx_pin_reg`, flags, and common probing.

## Integration points
The only compatible string in this file is `"fsl,imx7ulp-iomuxc1"`. Integration with GPIO direction control occurs through the `.gpio_set_direction` callback in `imx_pinctrl_soc_info`. Shared-register integration is advertised through `SHARE_MUX_CONF_REG`, `.mux_mask = BM_MUX_MODE`, and `.mux_shift = BP_MUX_MODE`.

## Risks
Direction changes are read-modify-write operations on shared mux/config registers, so incorrect masks could corrupt mux mode or other pad fields. The callback returns `-EINVAL` for pins with `mux_reg == -1`; callers and DTS data need to avoid GPIO direction operations on pads without mux registers. `ZERO_OFFSET_VALID` is important because zero offsets are meaningful for this register layout.

## Test/build signals
Build coverage should catch missing core definitions for shared-register fields and the direction callback type. Runtime validation should include probe of `"fsl,imx7ulp-iomuxc1"`, mux selection using the mask/shift fields, and GPIO input/output direction changes that verify `BM_IBE_ENABLED` and `BM_OBE_ENABLED` behavior without disturbing mux mode.

# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-armada-38x.c

## Purpose

This file provides Armada 38x-family pinctrl descriptors for the shared MVEBU pinctrl core. It covers multiple compatible SoCs, supplies MPP mode tables, GPIO ranges, variant selection, and a built-in platform driver wrapper.

## Important APIs/Data Structures

- The local enum defines variant bits for Armada 38x SoC differences.
- `armada_38x_mpp_modes` lists MPP alternate functions, including entries whose availability depends on variant flags.
- `armada_38x_pinctrl_info` is populated during probe.
- `armada_38x_pinctrl_of_match` matches `marvell,mv88f6810-pinctrl`, `marvell,mv88f6820-pinctrl`, and `marvell,mv88f6828-pinctrl`, carrying variant data.
- `armada_38x_mpp_controls` describes the MMIO control block.
- `armada_38x_mpp_gpio_ranges` exposes GPIO ranges for the family.
- `armada_38x_pinctrl_probe()` copies match-data variant bits into the SoC info before calling the shared probe.

## Control Flow

- OF matching selects the compatible-specific variant data.
- Probe fills controls, GPIO ranges, mode table, and mode count, then sets `pdev->dev.platform_data`.
- `mvebu_pinctrl_simple_mmio_probe()` performs the common MVEBU registration and MMIO setup.
- The shared core uses the variant field to filter or expose variant-qualified MPP modes.

## Dependencies

- Shared MVEBU pinctrl core and helper macros.
- Linux device property match-data, OF, and platform-driver APIs.
- Build selection through `CONFIG_PINCTRL_ARMADA_38X`, which selects `PINCTRL_MVEBU`.

## Integration Points

- Device trees bind with one of the Armada 38x compatible strings.
- Peripheral pinctrl states consume functions from `armada_38x_mpp_modes`.
- GPIO users rely on `armada_38x_mpp_gpio_ranges`.
- Variant data integrates SoC-specific function availability into the shared core.

## Risks

- Variant masks must match the compatible string; incorrect match data can expose invalid MPP functions or hide valid ones.
- `soc->nmodes` is derived from the first control's pin count, so control and mode tables must remain aligned.
- Mode table errors affect all Armada 38x variants unless guarded by the correct variant flags.

## Test/Build Signals

- Build signal: `CONFIG_PINCTRL_ARMADA_38X` should compile this file and `pinctrl-mvebu.o`.
- Probe signal: compatible strings for mv88f6810, mv88f6820, and mv88f6828 should bind to driver `armada-38x-pinctrl`.
- Runtime signal: pinctrl debug output should expose only the MPP modes valid for the matched variant.

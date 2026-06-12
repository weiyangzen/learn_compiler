# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-armada-cp110.c

## Purpose

This file supplies the Armada CP110/CP115 pinctrl description for the MVEBU core. It models MPP pins 0-62 and adapts one logical controller table to Armada 7K, Armada 8K CPM, Armada 8K CPS, and CP115 standalone integrations, where the same hardware exposes different pin subsets.

## Important APIs/data structures

- `armada_cp110_mpp_modes[]` is the 63-pin mux table, with functions for GPIO, device bus, audio, Ethernet, TDM, SPI, UART, SATA presence, SDIO, PTP, PCIe, and CP-to-CP signals.
- Variant masks `V_ARMADA_7K`, `V_ARMADA_8K_CPM`, `V_ARMADA_8K_CPS`, `V_CP115_STANDALONE`, and combined masks encode pin availability.
- `armada_cp110_pinctrl_of_match[]` maps four compatible strings to those masks.
- `armada_cp110_mpp_controls[]` defines one regmap-backed unnamed MPP 0-62 control.
- `mvebu_pinctrl_assign_variant()` writes a variant mask into every setting of a mode.
- `armada_cp110_pinctrl_probe()` allocates per-device SoC info, assigns mode variants, and invokes the regmap helper.

## Control flow

The platform probe requires a parent device. It allocates `struct mvebu_pinctrl_soc_info` with devm memory, reads match data into `soc->variant`, points the SoC info at the static controls and mode table, and then iterates every mode. Pins 0-31 are enabled for Armada 7K, Armada 8K CPS, and CP115; pins 32-38 and 44-62 are enabled for Armada 7K, Armada 8K CPM, and CP115; pins 39-43 are enabled only for Armada 8K CPM and CP115. The MVEBU core later filters settings whose variant does not match the current instance.

## Dependencies

This file depends on the MVEBU pinctrl core, platform/OF/property APIs, and a parent syscon regmap. It includes `linux/mfd/syscon.h` because the shared regmap probe uses the parent node as the register provider.

## Integration points

DT compatible strings identify whether the instance is 7K, 8K CPM, 8K CPS, or standalone CP115. DT pin states use the shared `marvell,function` and `marvell,pins` properties. Unlike many MVEBU SoC files, this file does not define GPIO ranges, so GPIO integration depends on whether the broader platform uses pinctrl only or supplies ranges elsewhere.

## Risks

The probe mutates the static `armada_cp110_mpp_modes[]` variant fields on every probe. That works only if instances use compatible variant assignment and are not racing with different variant expectations. The availability comments use "MMP" in places but the implementation is MPP-based. Incorrect variant masks can expose pins assigned to the wrong CP half on Armada 8K systems.

## Test/build signals

Build signals include successful compilation of range-case switch labels and regmap helper references. Runtime signals include successful parent regmap lookup, correct variant-filtered group/function tables for each compatible string, absence of unsupported pins 39-43 on Armada 7K, and successful mux writes through `regmap_update_bits()` at offset zero.

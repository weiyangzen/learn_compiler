# Research: sources/linux/drivers/clk/qcom/clk-regmap.h

## Purpose
- Declares the common base struct for Qualcomm regmap-backed clocks and the generic helper APIs implemented in `clk-regmap.c`.

## Important APIs/Data Structures
- `struct clk_regmap` embeds `clk_hw`, a `regmap` pointer, enable register/mask fields, and an inverted-enable flag.
- `to_clk_regmap()` is the standard cast helper used across all QCOM regmap clock implementations.
- Declares `clk_is_enabled_regmap()`, `clk_enable_regmap()`, `clk_disable_regmap()`, and `devm_clk_register_regmap()`.

## Control Flow
- Higher-level clock descriptors embed `struct clk_regmap` and either use the generic helpers directly or access the stored `regmap` from custom ops.
- Registration helpers may fill in `regmap` lazily during probe based on the owning device hierarchy.

## Dependencies
- Depends on `<linux/clk-provider.h>` and a forward declaration of `struct regmap`.

## Integration Points
- This is the base type shared by branch clocks, PLLs, muxes, dividers, and many SoC-specific composite clocks in this directory.

## Risks
- Because the struct is embedded by many higher-level clock types, field layout stability matters broadly across the QCOM clock code.
- Implicit parent-device regmap lookup can hide driver wiring mistakes until runtime.

## Test/Build Signals
- Broad compile usage across the directory is the main signal that the API remains stable.
- Runtime correctness depends on downstream users populating `enable_reg`, `enable_mask`, and `regmap` sensibly.

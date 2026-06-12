# Research: sources/linux/drivers/clk/mvebu/armada-39x.c

## Purpose
- Defines Armada 39x core clocks, including an exported `refclk`, and the associated peripheral gating description.

## Important APIs/Data Structures
- `armada_39x_coreclk_ratios[]` names `nbclk`, `hclk`, and `dclk`.
- `armada_39x_get_tclk_freq()`, `armada_39x_get_cpu_freq()`, `armada_39x_get_clk_ratio()`, and `armada_39x_refclk_ratio()` decode SAR low/high fields.
- `armada_39x_gating_desc[]` describes the smaller gateable-peripheral set.

## Control Flow
- `armada_39x_coreclk_init()` delegates root and derived clock creation to `mvebu_coreclk_setup()`.
- `armada_39x_clk_gating_init()` delegates gate-clock creation to `mvebu_clk_gating_setup()`.

## Dependencies
- Uses the common MVEBU helper layer.

## Integration Points
- Installed through `CLK_OF_DECLARE()` for `marvell,armada-390-core-clock` and `marvell,armada-390-gating-clock`.
- The optional `refclk` export is handled by the shared `mvebu_coreclk_setup()` path.

## Risks
- Ratios are fixed constants rather than SAR-table lookups, so this file assumes all supported modes share the same derived-clock relationships.
- Unsupported CPU-frequency selections return `0`, which can poison downstream fixed-factor registration.

## Test/Build Signals
- Build signal: pure early-init descriptor file.
- Runtime signal: root clock decoding emits an error for unsupported CPU modes.

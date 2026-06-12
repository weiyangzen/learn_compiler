# Research: sources/linux/drivers/clk/mvebu/armada-375.c

## Purpose
- Encodes Armada 375 core-clock ratios and gating-clock descriptors for use with the shared MVEBU clock helpers.

## Important APIs/Data Structures
- `armada_375_coreclk_ratios[]` names `l2clk` and `ddrclk`.
- `armada_375_get_tclk_freq()`, `armada_375_get_cpu_freq()`, and `armada_375_get_clk_ratio()` decode the combined CPU/DDR/L2 SAR mode.
- `armada_375_gating_desc[]` defines the SoC’s gateable peripheral clocks and parent relationships.

## Control Flow
- `armada_375_coreclk_init()` initializes core clocks only.
- `armada_375_clk_gating_init()` separately initializes the gating clock provider.

## Dependencies
- Uses `mvebu_coreclk_setup()` and `mvebu_clk_gating_setup()` from the shared MVEBU layer.

## Integration Points
- Connected through two `CLK_OF_DECLARE()` entries for `marvell,armada-375-core-clock` and `marvell,armada-375-gating-clock`.

## Risks
- Many CPU frequency table slots are zero, so unsupported SAR combinations translate to zero-rate root clocks.
- Parent relationships for some gates are implicit name-based links, which can break if naming conventions drift.

## Test/Build Signals
- Build signal: simple data-driven early-init file.
- Runtime signal: unsupported CPU-frequency selections emit an error and produce `0` rate.

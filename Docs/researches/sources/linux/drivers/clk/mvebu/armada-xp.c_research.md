# Research: sources/linux/drivers/clk/mvebu/armada-xp.c

## Purpose
- Encodes Armada XP root-clock and gate-clock topology using the shared MVEBU helper framework.

## Important APIs/Data Structures
- `axp_coreclk_ratios[]` names `nbclk`, `hclk`, and `dramclk`.
- `axp_get_cpu_freq()` and `axp_get_clk_ratio()` decode a split 64-bit SAR representation spanning `SARL` and `SARH`.
- `axp_gating_desc[]` lists exported gate clocks and special parent relationships for SATA links.

## Control Flow
- `axp_clk_init()` registers core clocks on the current node and, if present, looks up a separate gating-clock node and registers those gates too.

## Dependencies
- Reuses `mvebu_coreclk_setup()` and `mvebu_clk_gating_setup()` from the shared common layer.

## Integration Points
- Registered by `CLK_OF_DECLARE()` on `marvell,armada-xp-core-clock`.
- Depends on a sibling `marvell,armada-xp-gating-clock` node when gate clocks are desired.

## Risks
- Split-field decoding is more error-prone than the simpler SoCs because SAR bits are noncontiguous across two registers.
- Unsupported table entries again map to zero-rate behavior.

## Test/Build Signals
- Build signal: early-init descriptor file, paired with the separate dynamic CPU clock driver in `clk-cpu.c`.
- Runtime signal: logs unsupported CPU frequency selections.

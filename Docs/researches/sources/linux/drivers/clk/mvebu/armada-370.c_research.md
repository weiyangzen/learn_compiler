# Research: sources/linux/drivers/clk/mvebu/armada-370.c

## Purpose
- Describes Armada 370 core clocks and gate clocks using the shared MVEBU helper framework.

## Important APIs/Data Structures
- `a370_coreclk_ratios[]` names the derived clocks `nbclk`, `hclk`, and `dramclk`.
- `a370_get_tclk_freq()`, `a370_get_cpu_freq()`, and `a370_get_clk_ratio()` decode SAR fields.
- `a370_gating_desc[]` lists gateable peripheral clocks and any special parent relationships or flags.

## Control Flow
- `a370_clk_init()` looks up the optional separate gating-clock node, calls `mvebu_coreclk_setup()` for the current DT node, and then initializes gating clocks if present.

## Dependencies
- Uses shared helper APIs from `common.h/common.c`.

## Integration Points
- Registered with `CLK_OF_DECLARE()` for `marvell,armada-370-core-clock`.
- Optionally binds to a separate `marvell,armada-370-gating-clock` node for gate-clock export.

## Risks
- Ratio tables include many `{0,1}` entries for unsupported combinations; if SAR bits select those, derived clocks may become zero-rate fixed-factor registrations.
- SSCG deviation correction depends on a separate `sscg` node existing and being mappable.

## Test/Build Signals
- Build signal: early boot DT clock init, no probe/remove lifecycle.
- Runtime signal: unsupported CPU frequency selections and SSCG lookup failures are logged.

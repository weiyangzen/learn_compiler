# Research: sources/linux/drivers/clk/mvebu/dove.c

## Purpose
- Defines Dove root-clock decoding, gate-clock export, and optional divider-clock initialization through the shared MVEBU helper layer.

## Important APIs/Data Structures
- `dove_coreclk_ratios[]` names `l2clk` and `ddrclk`.
- `dove_get_tclk_freq()`, `dove_get_cpu_freq()`, and `dove_get_clk_ratio()` decode SAR fields for the Dove SoC.
- `dove_gating_desc[]` lists gateable peripheral clocks.

## Control Flow
- `dove_clk_init()` registers core clocks through `mvebu_coreclk_setup()`, then looks up and initializes an optional separate divider-clock node through `dove_divider_clk_init()`, then looks up and initializes an optional gating-clock node.

## Dependencies
- Uses the shared MVEBU helper layer plus the Dove-specific divider helper.

## Integration Points
- Registered through `CLK_OF_DECLARE(dove_clk, "marvell,dove-core-clock", ...)`.
- Cooperates with separate `marvell,dove-divider-clock` and `marvell,dove-gating-clock` nodes if present.

## Risks
- Unsupported or reserved SAR encodings still map through static arrays, with some entries equal to `0`.
- Clock initialization is distributed across multiple DT nodes, so missing sibling nodes reduce coverage silently.

## Test/Build Signals
- Build signal: early-init descriptor file paired with the dedicated divider implementation.
- Runtime signal: integration success depends on optional sibling-node discovery.

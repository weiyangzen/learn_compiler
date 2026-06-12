# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_padding.c

## Purpose
Implements the MediaTek display padding block, currently used in bypass mode with clean register initialization.

## Important APIs/Data Structures
`struct mtk_padding` stores the module clock, MMIO register base, and CMDQ client register metadata. Public helpers are `mtk_padding_clk_enable()`, `mtk_padding_clk_disable()`, `mtk_padding_start()`, and `mtk_padding_stop()`.

## Control Flow
Probe allocates state, gets the clock, maps registers, optionally acquires CMDQ client register metadata, enables runtime PM with devm, and registers as a component. Start writes enable plus bypass bits, then clears picture size, horizontal, vertical, and color registers to zero. Stop clears the control register. Component bind/unbind are empty placeholders.

## Dependencies
Uses platform resources, clk, component framework, runtime PM, optional MediaTek CMDQ, and MediaTek display component headers.

## Integration Points
Registered as a MediaTek display component for compatible `mediatek,mt8188-disp-padding`. The higher-level display pipeline calls its clock and start/stop helpers when this block is in the path.

## Risks
The start path relies on bypass mode and zeroed settings to avoid undefined hardware behavior. The CMDQ register base is acquired but not used by the current start/stop helpers, which program registers directly. Runtime PM is enabled but public clock helpers do not acquire a runtime PM reference.

## Test/Build Signals
Build requires MediaTek DRM component headers and optional CMDQ. Runtime signals include successful component add, clock enable, and no display corruption when the block is enabled in bypass mode.

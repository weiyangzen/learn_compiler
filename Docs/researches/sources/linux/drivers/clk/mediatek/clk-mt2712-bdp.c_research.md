# Research: sources/linux/drivers/clk/mediatek/clk-mt2712-bdp.c

## Purpose
This file implements the MT2712 BDPSYS clock domain. It publishes gates for bridge, VDI, display formatter, DI, NR, runtime bridge, and TVD-related clocks used by the display/video bridge subsystem.

## Important APIs/Data Structures
The local register bank is `bdp_cg_regs`; all gates live in `bdp_clks[]`, wrapped by `bdp_desc`. Gates use `mtk_clk_gate_ops_no_setclr`, reflecting a status-register-only enable model.

## Control Flow
The `mediatek,mt2712-bdpsys` match entry selects `bdp_desc`, and `mtk_clk_simple_probe()` handles the actual registration and provider publication. Remove is delegated to `mtk_clk_simple_remove()`.

## Dependencies
This driver depends on the shared gate helper and on MT2712 parent clocks such as `mm_sel`, `tvd_sel`, `di_sel`, and `nr_sel`, all defined higher up in the MT2712 main clock topology.

## Integration Points
It acts as a leaf consumer of MT2712 top mux outputs and as a provider for display/video bridge clients. The parent mix makes it one of the clearer examples of how the monolithic MT2712 top tree fans out into domain-specific gate providers.

## Risks
The table mixes display formatting and TV-decoder style clocks under one domain, so a wrong parent can affect only a narrow path and be hard to notice. No-setclr semantics also require accurate interpretation of status bits in the shared gate layer.

## Test/Build Signals
Successful registration under `mt2712-bdpsys` is the basic signal. At runtime, dependent display or bridge blocks should resolve these gate names cleanly; failures usually imply a mismatch in parent naming or gate polarity.

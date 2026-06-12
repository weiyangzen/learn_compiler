# Research: sources/linux/drivers/clk/mediatek/clk-mt6795-mfg.c

## Purpose
This is the MT6795 MFG clock leaf driver. It exposes a small gate-only provider for the GPU/manufacturing clock domain.

## Important APIs and data structures
- `struct mtk_gate_regs mfg_cg_regs` gives the set/clear/status offsets for the block.
- `struct mtk_gate mfg_clks[]` defines four gates: AXI, memory, 3D core, and 26 MHz backup.
- `struct mtk_clk_desc mfg_desc` packages the gate table for the generic simple probe path.
- The OF match table binds `mediatek,mt6795-mfgcfg` to `mfg_desc`.

## Control flow
There is no custom probe logic. `module_platform_driver()` registers a driver whose `.probe` is `mtk_clk_simple_probe()` and whose `.remove` is `mtk_clk_simple_remove()`. At probe time the common helper reads the descriptor from the match table, registers the four gates, and exposes the clock provider.

## Dependencies
This file depends only on the common MediaTek gate and clock descriptor helpers and on the MT6795 clock ID binding header. It uses standard Linux platform-driver and OF match support.

## Integration points
Parents such as `axi_mfg_in_sel`, `mem_mfg_in_sel`, `mfg_sel`, and `clk26m` must be provided by the MT6795 top clock driver. Downstream GPU-related drivers consume the exported `mfg_*` clocks.

## Risks
The file is structurally simple, but it is entirely name-driven. If the parent names from topckgen change, the gates still build but resolve incorrectly at runtime. Because the domain is GPU-related, missing the `mfg_bg3d` gate typically shows up as a functional graphics failure rather than an obvious probe error in this driver.

## Test and build signals
Primary signals are successful build against the MT6795 dt-binding header and clean probe through `mtk_clk_simple_probe()`. Runtime validation comes from GPU consumers obtaining and toggling the four clocks without unresolved-parent warnings.

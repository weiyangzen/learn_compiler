# Research: sources/linux/drivers/clk/mediatek/clk-mt6797-mm.c

## Purpose
This file defines the MT6797 multimedia subsystem gate provider. It covers a large display and MDP gate set across two MM register banks.

## Important APIs and data structures
- `struct mtk_gate_regs mm0_cg_regs` and `mm1_cg_regs` describe the two register banks.
- `struct mtk_gate mm_clks[]` enumerates SMI, MDP, DISP, DSI, DPI, MJC-adjacent, and fake-engine clocks.
- `struct mtk_clk_desc mm_desc` packages the gate table.
- `clk_mt6797_mm_id_table[]` uses a platform-device ID entry to pass the descriptor into `mtk_clk_pdev_probe()`.

## Control flow
The platform driver does not use OF match data. Instead, `mtk_clk_pdev_probe()` reads `driver_data` from the platform-device ID table entry named `clk-mt6797-mm`, registers the gate table, and exposes the provider. Removal is delegated to `mtk_clk_pdev_remove()`.

## Dependencies
The file depends on `clk-mtk.h`, `clk-gate.h`, the MT6797 clock binding header, and the Linux platform-device ID path. Parent names such as `mm_sel`, `dpi0_sel`, and `mjc_sel` must already be available.

## Integration points
This is the clock provider consumed by MT6797 display and multimedia clients. It also sits downstream of the top clock generator through names like `mm_sel` and `dpi0_sel`, and it provides clocks for memory-larb and output-interface pieces that many MM users share.

## Risks
The number of gates is large enough that ID ordering mistakes are plausible, especially because the driver uses platform-device IDs rather than the more common OF descriptor path. Since multiple clocks correspond to very similar display functions, maintenance errors can be hard to spot in code review.

## Test and build signals
Signals include successful build against the MT6797 bindings, correct matching of the `clk-mt6797-mm` platform device, and working resolution of display/MDP clock names by downstream MM clients. Display bring-up is the practical runtime check.

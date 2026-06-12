# Research: sources/linux/drivers/clk/mediatek/clk-mt8196-pextp.c

## Purpose
Defines MT8196 PEXTP AO gate clocks and reset mappings for two expansion/transport configuration blocks.

## Important APIs/Data Structures
- `struct mtk_gate_regs` tables `pext_cg_regs` describe the set/clear/status register banks that back the exported gates.
- Gate arrays such as `pext_clks` encode 25 gate definitions, mostly through `GATE_MTK`-style macros that bind clock IDs, parent names, shifts, and gate ops.
- Clock publication is grouped through descriptor objects `pext_mcd, pext1_mcd` that are passed to the common MediaTek probe helpers or selected through OF match data.
- The descriptor also carries an `mtk_clk_rst_desc`, so the clock provider doubles as a reset controller for the same hardware block.

## Control Flow
- The file is declarative: static tables are built at compile time and the runtime path is mostly delegated to `mtk_clk_simple_probe`, which consumes `OF match data` and publishes the descriptor without custom per-clock logic.
- Remove handling is paired with `mtk_clk_simple_remove`; either the helper tears down the published descriptor, or the custom remove path explicitly drops the OF provider, unregisters clocks, and frees `clk_data`.

## Dependencies
- Clock IDs come from `dt-bindings/clock/mediatek,mt8196-clock.h`, so the source and its corresponding DT bindings must stay synchronized.
- The implementation depends on the MediaTek clock helper layer provided by `clk-gate.h`, `clk-mtk.h`.
- Parent clock names referenced in this file include `tl`, `clk26m`, `ufs_pexpt0_mem_sub`, `ufs_pextp0_axi`, `tl_p1`, `tl_p2`, `pextp1_usb_axi`, `pextp1_usb_mem_sub`; they must be provided by other MTK clock drivers before consumers can resolve the full tree.
- Reset-controller helper code and reset DT bindings are also part of the dependency surface because the same provider publishes reset lines.

## Integration Points
- Device-tree integration is via compatibles: `mediatek,mt8196-pextp0cfg-ao`, `mediatek,mt8196-pextp1cfg-ao`.
- Once probing succeeds, the driver becomes a Common Clock Framework provider for downstream subsystem drivers and DT consumers.
- For reset-enabled variants, integration also extends to Linux reset-controller consumers that use the same node for reset lookups.

## Risks
- The gate tables are pure register metadata, so wrong bit positions, parent names, or register-bank selection would compile cleanly but break runtime clock enable sequencing.
- Reset index maps are embedded alongside the gate descriptor, so reset IDs, bank offsets, and clock domains must remain synchronized with the DT reset binding.

## Test/Build Signals
- The source exports device-table metadata, which is a compile-time signal that the driver is meant to bind through either OF matching or platform IDs in normal kernel builds.
- Module metadata is present, so this file is prepared for modular builds unless the driver registration macro forces built-in behavior.
- There are no file-local tests; the main build signal is successful compilation against the MediaTek clock framework and successful probe-time registration through the shared helper path.

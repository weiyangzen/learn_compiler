# Research: sources/linux/drivers/clk/mediatek/clk-mt8196-imp_iic_wrap.c

## Purpose
Defines MT8196 IMP I2C wrapper gates for the C, E, N, and W wrappers, each exposed through separate compatibles and clock descriptors.

## Important APIs/Data Structures
- `struct mtk_gate_regs` tables `imp_cg_regs, impn_hwv_regs` describe the set/clear/status register banks that back the exported gates.
- Gate arrays such as `impc_clks` encode 17 gate definitions, mostly through `GATE_MTK`-style macros that bind clock IDs, parent names, shifts, and gate ops.
- Clock publication is grouped through descriptor objects `impc_mcd, impe_mcd, impn_mcd, impw_mcd` that are passed to the common MediaTek probe helpers or selected through OF match data.
- Several gates also carry `hwv_regs` and hardware-voter gate ops, meaning enable/disable state can be mediated through a dedicated voter register bank instead of plain set/clear writes.

## Control Flow
- The file is declarative: static tables are built at compile time and the runtime path is mostly delegated to `mtk_clk_simple_probe`, which consumes `OF match data` and publishes the descriptor without custom per-clock logic.
- Remove handling is paired with `mtk_clk_simple_remove`; either the helper tears down the published descriptor, or the custom remove path explicitly drops the OF provider, unregisters clocks, and frees `clk_data`.

## Dependencies
- Clock IDs come from `dt-bindings/clock/mediatek,mt8196-clock.h`, so the source and its corresponding DT bindings must stay synchronized.
- The implementation depends on the MediaTek clock helper layer provided by `clk-gate.h`, `clk-mtk.h`.
- Parent clock names referenced in this file include `i2c_p`, `i2c_east`, `i2c_north`, `i2c_west`; they must be provided by other MTK clock drivers before consumers can resolve the full tree.

## Integration Points
- Device-tree integration is via compatibles: `mediatek,mt8196-imp-iic-wrap-c`, `mediatek,mt8196-imp-iic-wrap-e`, `mediatek,mt8196-imp-iic-wrap-n`, `mediatek,mt8196-imp-iic-wrap-w`.
- The runtime descriptor/PLL table is selected from match data, so DT compatibility directly controls which clock inventory is registered.
- Once probing succeeds, the driver becomes a Common Clock Framework provider for downstream subsystem drivers and DT consumers.

## Risks
- The gate tables are pure register metadata, so wrong bit positions, parent names, or register-bank selection would compile cleanly but break runtime clock enable sequencing.
- Hardware-voter-backed gates add another failure mode: the normal gate register and the HWV register bank must stay paired correctly or the software view of enable state can diverge from hardware policy control.

## Test/Build Signals
- The source exports device-table metadata, which is a compile-time signal that the driver is meant to bind through either OF matching or platform IDs in normal kernel builds.
- Module metadata is present, so this file is prepared for modular builds unless the driver registration macro forces built-in behavior.
- There are no file-local tests; the main build signal is successful compilation against the MediaTek clock framework and successful probe-time registration through the shared helper path.

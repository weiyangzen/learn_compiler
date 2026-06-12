# Research: sources/linux/drivers/clk/mediatek/clk-mt8196-peri_ao.c

## Purpose
Defines MT8196 always-on peripheral gates for UART, SPI, PWM, flash, and related AO fabric clocks.

## Important APIs/Data Structures
- `struct mtk_gate_regs` tables `peri_ao0_cg_regs, peri_ao1_cg_regs, peri_ao1_hwv_regs, peri_ao2_cg_regs` describe the set/clear/status register banks that back the exported gates.
- Gate arrays such as `peri_ao_clks` encode 38 gate definitions, mostly through file-local gate initializer macros that bind clock IDs, parent names, shifts, gate ops, and sometimes parent-enable flags.
- Clock publication is grouped through descriptor objects `peri_ao_mcd` that are passed to the common MediaTek probe helpers or selected through OF match data.
- Several gates also carry `hwv_regs` and hardware-voter gate ops, meaning enable/disable state can be mediated through a dedicated voter register bank instead of plain set/clear writes.

## Control Flow
- The file is declarative: static tables are built at compile time and the runtime path is mostly delegated to `mtk_clk_simple_probe`, which consumes `OF match data` and publishes the descriptor without custom per-clock logic.
- Remove handling is paired with `mtk_clk_simple_remove`; either the helper tears down the published descriptor, or the custom remove path explicitly drops the OF provider, unregisters clocks, and frees `clk_data`.

## Dependencies
- Clock IDs come from `dt-bindings/clock/mediatek,mt8196-clock.h`, so the source and its corresponding DT bindings must stay synchronized.
- The implementation depends on the MediaTek clock helper layer provided by `clk-gate.h`, `clk-mtk.h`.
- Parent clock names referenced in this file include `uart`, `p_axi`, `pwm`, `spi0_b`, `spi1_b`, `spi2_b`, `spi3_b`, `spi4_b`; they must be provided by other MTK clock drivers before consumers can resolve the full tree.

## Integration Points
- Device-tree integration is via compatibles: `mediatek,mt8196-pericfg-ao`.
- Once probing succeeds, the driver becomes a Common Clock Framework provider for downstream subsystem drivers and DT consumers.

## Risks
- The gate tables are pure register metadata, so wrong bit positions, parent names, or register-bank selection would compile cleanly but break runtime clock enable sequencing.
- Hardware-voter-backed gates add another failure mode: the normal gate register and the HWV register bank must stay paired correctly or the software view of enable state can diverge from hardware policy control.

## Test/Build Signals
- The source exports device-table metadata, which is a compile-time signal that the driver is meant to bind through either OF matching or platform IDs in normal kernel builds.
- Module metadata is present, so this file is prepared for modular builds unless the driver registration macro forces built-in behavior.
- There are no file-local tests; the main build signal is successful compilation against the MediaTek clock framework and successful probe-time registration through the shared helper path.

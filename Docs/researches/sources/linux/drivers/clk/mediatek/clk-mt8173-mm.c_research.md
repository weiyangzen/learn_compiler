# Research: sources/linux/drivers/clk/mediatek/clk-mt8173-mm.c

## Purpose
Provides subsystem-local gate clocks for the block described by MediaTek MT8173 MultiMedia clocks driver. The file is table-driven: register layouts and gate descriptors are declared statically and then handed to the generic MediaTek clock probe path.

## Important APIs/Data Structures
- `mtk_gate` tables: `mt8173_mm_clks`.
- Clock descriptors: `mm_desc`.
- Registration entry points: probe `mtk_clk_pdev_probe()`, remove `mtk_clk_pdev_remove()`.

## Control Flow
- Probe logic is file-local rather than purely generic, so the initialization sequence matters as much as the descriptor tables.
- Removal is handled by `mtk_clk_pdev_remove()`, which means provider teardown follows the same ordering implied by probe and the descriptor dependencies.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8173-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration.

## Integration Points
- Device-tree nodes matched by none called out in this file obtain their provider data from `mm_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.

## Risks
- This is a gate-focused driver, so the main risks are wrong status bit mappings, incorrect parent names, or exposing a gate that firmware expects to remain running.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful provider registration after the file-local probe sequence completes without hitting its explicit unwind labels.

# Research: sources/linux/drivers/clk/mediatek/clk-mt8186-mcu.c

## Purpose
Provides CPU or MCU-side mux selection data for the mcusys domain, focusing on parent choice rather than large gate tables so frequency-management code can switch among PLL sources safely.

## Important APIs/Data Structures
- Clock descriptors: `mcu_desc`.
- Registration entry points: probe `mtk_clk_simple_probe()`, remove `mtk_clk_simple_remove()`.
- DT match table: `of_match_clk_mt8186_mcu` for `mediatek,mt8186-mcusys`.

## Control Flow
- The driver uses `mtk_clk_simple_probe()`, so runtime flow is almost entirely descriptor-driven: the DT match table selects `mcu_desc`, and the common helper registers the clocks described there for compatibles `mediatek,mt8186-mcusys`.
- Removal is handled by `mtk_clk_simple_remove()`, which means provider teardown follows the same ordering implied by probe and the descriptor dependencies.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8186-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration.
- The clock topology also depends on upstream parent names declared in this file, such as `clk26m`, `armpll_ll`, `mainpll`, `univpll_d2`, `armpll_bl`, `ccipll`.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8186-mcusys` obtain their provider data from `mcu_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.

## Risks
- These tables define shared roots or routing decisions. A wrong parent name, mux width, gate bit, or reset offset can break multiple unrelated devices at once because many other drivers inherit clocks from this provider.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt8186-mcusys` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.

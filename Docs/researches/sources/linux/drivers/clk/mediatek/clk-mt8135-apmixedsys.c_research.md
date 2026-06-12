# Research: sources/linux/drivers/clk/mediatek/clk-mt8135-apmixedsys.c

## Purpose
Implements the MediaTek MT8135 apmixedsys clocks driver provider for this SoC, primarily by describing PLL control registers and publishing those PLL outputs to the common clock framework.

## Important APIs/Data Structures
- `mtk_pll_data` tables: `plls`.
- Registration entry points: probe `clk_mt8135_apmixed_probe()`, remove `clk_mt8135_apmixed_remove()`.
- DT match table: `of_match_clk_mt8135_apmixed` for `mediatek,mt8135-apmixedsys`.

## Control Flow
- `clk_mt8135_apmixed_probe()` allocates a `clk_hw_onecell_data`, registers the `plls[]` table with `mtk_clk_register_plls()`, and publishes the provider with `of_clk_add_hw_provider()`.
- The failure path explicitly unwinds PLL registration and clock-data allocation, and `clk_mt8135_apmixed_remove()` mirrors that cleanup by deleting the provider, unregistering PLLs, and freeing the onecell container.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-pll.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8135-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration, OF matching and MMIO discovery.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8135-apmixedsys` are backed directly by `plls`, and downstream SoC drivers consume the resulting clock IDs through the common clock framework provider published here.

## Risks
- PLL drivers are register-sensitive: wrong power, enable, divider, or PCW metadata can destabilize every downstream clock derived from the provider, not just one leaf consumer.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful provider registration after the file-local probe sequence completes without hitting its explicit unwind labels.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.

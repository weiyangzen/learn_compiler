# Research: sources/linux/drivers/clk/mediatek/clk-mt8167-apmixedsys.c

## Purpose
Implements the MediaTek MT8167 apmixedsys clocks driver provider for this SoC, primarily by describing PLL control registers and publishing those PLL outputs to the common clock framework.

## Important APIs/Data Structures
- `mtk_pll_data` tables: `plls`.
- `mtk_clk_divider` tables: `adj_divs`.
- Registration entry points: probe `clk_mt8167_apmixed_probe()`.
- DT match table: `of_match_clk_mt8167_apmixed` for `mediatek,mt8167-apmixedsys`.

## Control Flow
- `clk_mt8167_apmixed_probe()` first maps the MMIO resource, allocates devm-managed clock data, registers the PLL table, then registers the `adj_divs[]` divider block against the mapped base before publishing the provider.
- The unwind path is two-stage: divider registration is rolled back before PLL unregistration, which matters because the divider outputs are derived from the same apmixed block.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-pll.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8167-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration, OF matching and MMIO discovery.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8167-apmixedsys` are backed directly by `plls`, `adj_divs`, and downstream SoC drivers consume the resulting clock IDs through the common clock framework provider published here.

## Risks
- PLL drivers are register-sensitive: wrong power, enable, divider, or PCW metadata can destabilize every downstream clock derived from the provider, not just one leaf consumer.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful provider registration after the file-local probe sequence completes without hitting its explicit unwind labels.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.

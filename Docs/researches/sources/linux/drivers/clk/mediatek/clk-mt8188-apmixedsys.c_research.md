# Research: sources/linux/drivers/clk/mediatek/clk-mt8188-apmixedsys.c

## Purpose
Implements the MediaTek MT8188 apmixedsys clocks driver provider for this SoC, primarily by describing PLL control registers and publishing those PLL outputs to the common clock framework.

## Important APIs/Data Structures
- `mtk_pll_data` tables: `plls`.
- `mtk_gate` tables: `apmixed_clks`.
- Registration entry points: probe `clk_mt8188_apmixed_probe()`, remove `clk_mt8188_apmixed_remove()`.
- DT match table: `of_match_clk_mt8188_apmixed` for `mediatek,mt8188-apmixedsys`.

## Control Flow
- `clk_mt8188_apmixed_probe()` allocates onecell clock storage, registers the `plls[]` table, registers the local `apmixed_clks[]` gate block, then adds the hardware-clock provider and stores the container in `platform_set_drvdata()` for later teardown.
- Removal explicitly deletes the provider and unregisters gates before PLLs, which matches the dependency ordering encoded in the descriptor tables.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`, `clk-pll.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mediatek,mt8188-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8188-apmixedsys` are backed directly by `plls`, `apmixed_clks`, and downstream SoC drivers consume the resulting clock IDs through the common clock framework provider published here.

## Risks
- PLL drivers are register-sensitive: wrong power, enable, divider, or PCW metadata can destabilize every downstream clock derived from the provider, not just one leaf consumer.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful provider registration after the file-local probe sequence completes without hitting its explicit unwind labels.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.

# Research: sources/linux/drivers/clk/mediatek/clk-mt8183-apmixedsys.c

## Purpose
Implements the MediaTek MT8183 apmixedsys clocks driver provider for this SoC, primarily by describing PLL control registers and publishing those PLL outputs to the common clock framework.

## Important APIs/Data Structures
- `mtk_pll_data` tables: `plls`.
- `mtk_gate` tables: `apmixed_clks`.
- Registration entry points: probe `clk_mt8183_apmixed_probe()`.
- DT match table: `of_match_clk_mt8183_apmixed` for `mediatek,mt8183-apmixedsys`.

## Control Flow
- `clk_mt8183_apmixed_probe()` uses a devm-mapped resource and devm clock-data allocation, registers the PLL list, then registers the local `apmixed_clks[]` gate table before exposing the provider.
- Because the driver is declared with `builtin_platform_driver()`, it is intended to be available during built-in init rather than only as a loadable module.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`, `clk-pll.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8183-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration, OF matching and MMIO discovery.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8183-apmixedsys` are backed directly by `plls`, `apmixed_clks`, and downstream SoC drivers consume the resulting clock IDs through the common clock framework provider published here.

## Risks
- PLL drivers are register-sensitive: wrong power, enable, divider, or PCW metadata can destabilize every downstream clock derived from the provider, not just one leaf consumer.
- The file marks some clocks as `CLK_IS_CRITICAL`, which means an incorrect edit can accidentally make a boot-critical path switchable or disableable.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful provider registration after the file-local probe sequence completes without hitting its explicit unwind labels.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.

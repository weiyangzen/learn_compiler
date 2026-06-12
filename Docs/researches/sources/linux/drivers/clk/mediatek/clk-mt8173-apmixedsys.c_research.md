# Research: sources/linux/drivers/clk/mediatek/clk-mt8173-apmixedsys.c

## Purpose
Implements the MediaTek MT8173 apmixed clocks driver provider for this SoC, primarily by describing PLL control registers and publishing those PLL outputs to the common clock framework.

## Important APIs/Data Structures
- `mtk_pll_data` tables: `plls`.
- Registration entry points: probe `clk_mt8173_apmixed_probe()`, remove `clk_mt8173_apmixed_remove()`.
- DT match table: `of_match_clk_mt8173_apmixed` for `mediatek,mt8173-apmixedsys`.

## Control Flow
- `clk_mt8173_apmixed_probe()` is more involved than the simple gate drivers: it maps registers, allocates onecell storage, parses FHCTL configuration with `fhctl_parse_dt()`, registers PLL/FH pairs through `mtk_clk_register_pllfhs()`, then adds a custom `ref2usb_tx` clock and an `hdmi_ref` divider before publishing the provider.
- Cleanup has to unwind the custom clocks in reverse order, then unregister the PLLFH block and free both the clock-data container and the temporary I/O mapping.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-pll.h`, `clk-pllfh.h`, `clk-fhctl.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8173-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration, OF matching and MMIO discovery.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8173-apmixedsys` are backed directly by `plls`, and downstream SoC drivers consume the resulting clock IDs through the common clock framework provider published here.

## Risks
- PLL drivers are register-sensitive: wrong power, enable, divider, or PCW metadata can destabilize every downstream clock derived from the provider, not just one leaf consumer.
- FHCTL coupling adds another coordination point: PLL definitions and FH companion metadata have to stay aligned or frequency-hopping capable PLLs will be registered inconsistently.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful provider registration after the file-local probe sequence completes without hitting its explicit unwind labels.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.

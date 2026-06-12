# Research: sources/linux/drivers/clk/mediatek/clk-mt7988-xfipll.c

## Purpose
Implements the MT7988 XFI PLL clock provider, combining a fixed-factor PLL output, a gate that exposes the enable bit, and a file-local analog-register workaround that must run before the common MediaTek clock registration path.

## Important APIs/Data Structures
- `mtk_fixed_factor` tables: `xfipll_divs`.
- `mtk_gate` tables: `xfipll_clks`.
- Clock descriptors: `xfipll_desc`.
- Registration entry points: probe `clk_mt7988_xfipll_probe()`, remove `mtk_clk_simple_remove()`.
- DT match table: `of_match_clk_mt7988_xfipll` for `mediatek,mt7988-xfi-pll`.

## Control Flow
- The custom `clk_mt7988_xfipll_probe()` path maps the register block with `of_iomap()`, writes `RG_XFI_PLL_ANA_SWWA` to `XFI_PLL_ANA_GLB8` as a documented USXGMII PLL workaround, unmaps the region, and only then delegates descriptor registration to `mtk_clk_simple_probe()`.
- Removal follows the generic simple-clock path, so the only file-local side effect before common registration is the workaround write.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mediatek,mt7988-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration, OF matching and MMIO discovery.

## Integration Points
- Device-tree nodes matched by `mediatek,mt7988-xfi-pll` obtain their provider data from `xfipll_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.

## Risks
- PLL drivers are register-sensitive: wrong power, enable, divider, or PCW metadata can destabilize every downstream clock derived from the provider, not just one leaf consumer.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt7988-xfi-pll` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.

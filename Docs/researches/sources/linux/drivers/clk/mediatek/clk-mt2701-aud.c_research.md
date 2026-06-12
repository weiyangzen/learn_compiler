# Research: sources/linux/drivers/clk/mediatek/clk-mt2701-aud.c

## Purpose
This file is the MT2701 audio subsystem clock provider. It describes four audio gate register banks and exposes a large onecell clock domain for AFE, I2S, SPDIF, HDMI audio, ASRC, and memory-ASRC related clocks.

## Important APIs/Data Structures
Important local structures are the four `mtk_gate_regs` blocks (`audio0_cg_regs` through `audio3_cg_regs`), the `audio_clks[]` gate table, and `audio_desc`. The driver uses `mtk_clk_simple_probe()` for clock registration but adds a custom probe wrapper that calls `devm_of_platform_populate()`.

## Control Flow
Probe first delegates to `mtk_clk_simple_probe()`, which registers the gate table and provider for the `mediatek,mt2701-audsys` compatible. If that succeeds, the driver populates child platform devices from DT; remove performs the reverse order by depopulating children and then calling `mtk_clk_simple_remove()`.

## Dependencies
The file depends on `clk-gate.h`, `clk-mtk.h`, MT2701 dt-binding IDs, and the generic OF platform population helpers. All gate entries use `mtk_clk_gate_ops_no_setclr`, reflecting audio registers whose set/clear/status live at the same offsets.

## Integration Points
Its parent clock names tie directly into the MT2701 top clock driver, especially `aud_intbus_sel`, `audpll_sel`, `aud_mux*`, and `asm_h_sel`. The extra OF child population step indicates this node also hosts additional audio subdevices that depend on the clock provider being present first.

## Risks
The mixed use of dummy IDs and real gates means client code must tolerate intentionally missing clock implementations. The custom child-population sequence is also a notable integration risk: if platform population fails, the driver must unwind clock registration cleanly or later audio probing may become inconsistent.

## Test/Build Signals
Build signals include successful resolution of MT2701 audio dt-bindings and OF platform helpers. Runtime signals are successful child-device population after provider registration and correct operation of the no-setclr audio gate banks.

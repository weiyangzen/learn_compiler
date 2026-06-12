# Research: sources/linux/drivers/clk/mediatek/clk-mt7622-aud.c

## Purpose
This file implements the MT7622 audio clock domain. It provides the audsys gate set and additionally populates child platform devices under the audio node after clock registration.

## Important APIs and data structures
- `struct mtk_gate_regs audio0_cg_regs` through `audio3_cg_regs` describe four audio gate banks.
- `struct mtk_gate audio_clks[]` contains the audio bus, I2S, TDM, AFE, ASRC, and memory-asrc related gates.
- `struct mtk_clk_desc audio_desc` packages the gate descriptor.
- `clk_mt7622_aud_probe()` wraps `mtk_clk_simple_probe()` and then calls `devm_of_platform_populate()`.
- `clk_mt7622_aud_remove()` depopulates child devices and removes the clock provider.

## Control flow
Probe first invokes the generic simple-probe helper to register the clock provider. If that succeeds, it populates child OF platform devices below the audio node. If child population fails, it explicitly calls `mtk_clk_simple_remove()` to unwind clock registration. Remove performs the reverse order: depopulate children first, then remove the clock provider.

## Dependencies
This file depends on the common MediaTek gate/clock descriptor helpers, Linux OF platform population helpers, and the MT7622 clock binding header. The audio gates also depend on parent names from the MT7622 top clock tree, such as `audio_sel`, `aud1_sel`, `aud2_sel`, `asm_h_sel`, and related sources.

## Integration points
Beyond exporting clocks, the file integrates directly with child device instantiation under the audio node. That makes it both a clock provider and a local bus-enabler for subordinate audio hardware. Downstream audio drivers depend on both successful clock registration and successful child population.

## Risks
The dual role of clock provider plus child-platform-population makes this file more coupled than most leaf drivers. A failure in child creation forces explicit rollback of clock registration, so maintenance changes need to preserve the unwind ordering. Audio domains also tend to depend on nuanced parent selection, which is only expressed through string-linked parent names.

## Test and build signals
Signals include successful simple-probe registration, successful `devm_of_platform_populate()`, and correct removal behavior via `of_platform_depopulate()`. Runtime checks are whether child audio devices appear and can resolve the audio gate names they need.

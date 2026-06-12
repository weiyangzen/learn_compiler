# Research: sources/linux/drivers/clk/mediatek/clk-mt6765-audio.c

## Purpose
This file is the MT6765 audio subsystem clock provider. It exposes AFE, audio PLL/tuner, ADC/DAC, TML, and I2S bit-clock gates across two compact gate banks.

## Important APIs/Data Structures
Important structures are `audio0_cg_regs`, `audio1_cg_regs`, `audio_clks[]`, and `audio_desc`. All gates use `mtk_clk_gate_ops_no_setclr`, which matches the audio block’s register style.

## Control Flow
Probe is handled by `mtk_clk_simple_probe()` using the `mediatek,mt6765-audsys` OF match entry. The common helper registers the gate set as a onecell provider and handles removal symmetrically.

## Dependencies
The file depends on shared gate helpers, MT6765 audio dt-bindings, and top-level parents from `clk-mt6765.c`, especially `audio_ck` and `aud_engen1_ck`.

## Integration Points
This leaf driver sits downstream of the MT6765 main topckgen driver, which selects the actual audio-rate sources. Audio clients acquire these local gates to enable functional blocks after the upstream audio tree has been configured.

## Risks
Audio blocks are sensitive to parent-rate correctness, but that logic lives upstream; locally, the main risks are no-setclr polarity assumptions and any mismatch between gate IDs and consumer expectations.

## Test/Build Signals
Expected signals are successful provider registration and stable acquisition by MT6765 audio clients. Since the file is a straightforward table, probe or playback failures usually point either here or to the upstream audio parent selections.

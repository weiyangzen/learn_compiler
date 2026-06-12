# Research: sources/linux/drivers/clk/mediatek/clk-mt6779-aud.c

## Purpose
This file implements the MT6779 audio subsystem clock provider. It exposes a broad audio gate set for AFE, 22M/24M sources, tuners, TDM, ADC/DAC, multiple I2S bit clocks, ASRC paths, and hi-res audio blocks.

## Important APIs/Data Structures
Important structures are `audio0_cg_regs`, `audio1_cg_regs`, `audio_clks[]`, and `audio_desc`. All gates use `mtk_clk_gate_ops_no_setclr`, with parent names split across `audio_sel`, `aud_eng1_sel`, `aud_eng2_sel`, and `audio_h_sel`.

## Control Flow
The `mediatek,mt6779-audio` match selects `audio_desc`, and `mtk_clk_simple_probe()` registers the gate set as a onecell provider. Removal goes through the common simple-remove helper.

## Dependencies
It depends on the shared gate layer, MT6779 dt-bindings, and upstream parents defined in the MT6779 main clock topology outside this subset. The large gate list assumes those parent names remain stable.

## Integration Points
This driver is the local enable layer for MT6779 audio consumers. It translates top-level audio-rate selections into individually gateable functional clocks used by playback, capture, ASRC, and hi-res data paths.

## Risks
The domain is large and parent-rich, so parent-name drift is a realistic integration risk. The no-setclr style also means hardware status interpretation must remain aligned with the shared helper’s assumptions.

## Test/Build Signals
Build success checks dt-bindings and shared helpers; runtime signals are successful provider registration and healthy acquisition by MT6779 audio clients. Partial failures in only hi-res or only I2S paths would point to specific table entries rather than to the entire domain.

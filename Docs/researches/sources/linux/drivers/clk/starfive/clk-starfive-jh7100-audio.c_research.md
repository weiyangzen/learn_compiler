# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh7100-audio.c

## Purpose
This file describes and registers the JH7100 audio clock tree, including audio master clocks, I2S/SPDIF/PDM paths, APB/AHB bus gates, and a few external audio-facing clock inputs.

## Important APIs/Data Structures
The central table is `jh7100_audclk_data[]`, built from `JH71X0_*` macros. Runtime state lives in `struct jh71x0_clk_priv` and `struct jh71x0_clk`. `jh7100_audclk_probe()` allocates the private structure, fills parent mappings, selects ops with `starfive_jh71x0_clk_ops()`, and exposes clocks through `jh71x0_clk_get()`.

## Control Flow
Probe maps one MMIO resource, iterates over all local clock IDs, resolves each parent either to another local clock or to external firmware names like `audio_src` and `dom7ahb_bus`, registers every hardware clock, and finally installs an OF clock provider. The platform driver is module-based.

## Dependencies
It depends on the JH71X0 helper layer, the JH7100 audio DT binding header, generic platform-device support, and the common clock framework.

## Integration Points
Integration is through compatible `starfive,jh7100-audclk` and the exported provider created by `devm_of_clk_add_hw_provider()`. Other drivers consume these clocks by the binding IDs.

## Risks
The parent-resolution logic is manual and string-based for external clocks, so a wrong ID or firmware-name mapping breaks the tree silently. Audio paths also contain inversions and mux/divider combinations where parent ordering matters for generated bit clocks and LR clocks.

## Test/Build Signals
Signals include successful module probe, registration of all `JH7100_AUDCLK_END` entries, and correct dependency on `CLK_STARFIVE_JH7100`. Runtime validation should focus on I2S/SPDIF rate generation and external-parent resolution.

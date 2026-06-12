# Research: sources/linux/sound/soc/sof/mediatek/mt8195/Makefile

## Purpose
This Makefile defines the MT8195 SOF platform module composition. It groups the MT8195 platform, clock, and loader sources into one build target.

## Important APIs/Data Structures
It defines `snd-sof-mt8195-y := mt8195.o mt8195-clk.o mt8195-loader.o` and maps `CONFIG_SND_SOC_SOF_MT8195` to `snd-sof-mt8195.o`.

## Control Flow
The kernel build system includes the three objects when MT8195 SOF support is built.

## Dependencies
It depends on `CONFIG_SND_SOC_SOF_MT8195` and the MediaTek common helper object from the parent Makefile.

## Integration Points
The resulting module registers the MT8195 OF platform driver and imports SOF Xtensa and MediaTek common namespaces.

## Risks
Dropping the clock or loader object would break symbols referenced by `mt8195.c`. Module naming must remain aligned with Kbuild expectations.

## Test/Build Signals
Build logs should show `snd-sof-mt8195.o` linked from `mt8195.o`, `mt8195-clk.o`, and `mt8195-loader.o` when enabled.

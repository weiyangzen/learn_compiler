# Research: sources/linux/sound/soc/au1x/psc.h

## Purpose
This header defines shared state and register-address helper macros for Au1x PSC audio drivers. It is included by PSC AC97/I2S drivers and also by older Au1x audio code that reuses the same private data shape.

## Important APIs and Data Structures
- `struct au1xpsc_audio_data` contains the MMIO base pointer, cached hardware config, current rate, instance DAI driver copy, two PM scratch registers, a mutex, and playback/capture DMA IDs.
- Macros such as `PSC_CTRL(x)`, `PSC_SEL(x)`, `I2S_CFG(x)`, `AC97_CFG(x)`, and `AC97_STAT(x)` compute register addresses relative to `mmio`.
- The header wraps declarations with `_AU1X_PCM_H`.

## Control Flow
There is no executable control flow. Runtime drivers fill `au1xpsc_audio_data` during probe and use the macros whenever they access PSC, I2S, or AC97 registers.

## Dependencies
The macro offsets come from Au1xxx PSC headers included by the C files before or alongside this header. Users must include ASoC declarations for `struct snd_soc_dai_driver` and Linux mutex declarations.

## Integration Points
`psc-ac97.c`, `psc-i2s.c`, `ac97c.c`, `i2sc.c`, and DMA-related machine glue use this shared structure for drvdata and DMA ID exchange. CPU DAI startup callbacks pass `dmaids` to the PCM platform components.

## Risks
The generic structure name covers both PSC and older non-PSC controllers, so fields are not meaningful in every user. Register macros assume `mmio` points to the correct controller base and that offset definitions are in scope. Shared cached fields like `cfg` and `rate` require driver-level locking when modified across active streams.

## Test and Build Signals
Build signals are compile success of all Au1x audio drivers that include this header. Runtime signals are indirect: correct MMIO register access, correct DMA ID handoff, and no structure layout mismatches across PSC AC97/I2S and legacy controller users.

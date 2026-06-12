# Research: sources/linux/sound/soc/sof/nocodec.c

## Purpose
Implements a dummy ASoC machine driver for SOF systems without an external codec machine driver.

## Important APIs/Data Structures
Uses `sof_nocodec_card`, generated `struct snd_soc_dai_link` entries, dummy codec link components, and platform data `struct snd_soc_acpi_mach`.

## Control Flow
Probe receives machine data, builds one BE DAI link per SOF DAI driver, marks links no-PCM, assigns CPU/platform/dummy-codec components, sets playback/capture-only flags, installs `sof_pcm_dai_link_fixup`, then registers the card.

## Dependencies
Depends on ASoC card/link APIs, SOF topology naming, dummy codec component, and `sof_pcm_dai_link_fixup()`.

## Integration Points
Registered as platform driver `sof-nocodec`; SOF platform descriptors use nocodec topology filenames to create this fallback card.

## Risks
The global card is mutated per probe, so multiple simultaneous nocodec devices would need scrutiny. Link generation assumes valid DAI driver arrays in machine parameters.

## Test/Build Signals
Runtime validation includes successful platform driver probe, card registration, generated BE links matching DAI driver count, and ALSA controls/PCM topology loading with nocodec topology.

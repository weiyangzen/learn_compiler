# Research: sources/linux/sound/soc/tegra/tegra_isomgr_bw.h

## Purpose
This header declares the Tegra ADMA bandwidth manager interface and its state container.

## Important APIs/data structures
`STREAM_TYPE` defines two stream directions: playback and capture. `struct tegra_adma_isomgr` contains the mutex protecting bandwidth accounting, an interconnect path handle, `bw_per_dev[STREAM_TYPE]` arrays, aggregate `current_bandwidth`, `max_pcm_device`, and `max_bw`. Function prototypes cover registration, unregistration, and per-stream bandwidth changes.

## Control flow
The header contains no executable flow. `tegra_isomgr_adma_register()` creates and attaches state to ADMAIF, `tegra_isomgr_adma_setbw()` updates the accounting arrays and ICC request as PCM streams start or stop, and `tegra_isomgr_adma_unregister()` destroys the mutex during teardown.

## Dependencies
The declarations require kernel types such as `struct mutex`, `struct icc_path`, `u32`, `struct device`, `struct snd_pcm_substream`, and `struct snd_soc_dai` from includers. It is meant for Tegra ADMAIF code rather than a generic ASoC interface.

## Integration points
ADMAIF device probe can register the manager, DAI stream callbacks can set bandwidth, and driver remove can unregister it. The interconnect path named by the implementation links audio DMA to the SoC bandwidth governor.

## Risks
The `bw_per_dev` pointers must be allocated for each stream direction before use. Stream indices are assumed to match ALSA playback/capture constants and remain below `STREAM_TYPE`. Consumers must avoid calling setbw after unregister or before successful register.

## Test/build signals
Compilation of ADMAIF users validates the prototype contract. Runtime validation comes from successful ICC path acquisition and correct per-device accounting when streams transition between running and stopped states. Edge tests should include invalid PCM device numbers and missing interconnect properties.

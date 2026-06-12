# Research: sources/linux/sound/soc/codecs/rt712-sdca.c

## Purpose
This file implements the integrated RT712 SDCA ASoC codec component, covering headset codec, optional speaker amplifier, and optional DMIC mic-array behavior. It provides register helpers, calibration, jack/button handling, ALSA controls, DAPM routes, component drivers, DAIs, stream setup, version-specific initialization, and exported init/I/O init hooks for the SoundWire glue.

## Important APIs/data structures
`struct rt712_sdca_priv` from `rt712-sdca.h` holds byte and MBQ regmaps, primary and DMIC components, SoundWire slave, bus params, jack work, locks, interrupt status, hardware/version IDs, optional DMIC-function discovery, and mute shadow state for FU05, FU0F, and FU1E. Public entry points are `rt712_sdca_init()`, `rt712_sdca_io_init()`, and `rt712_sdca_jack_detect()`. Important internal groups include indexed register helpers, headset/button detection, gain/mute controls, mux controls, DAPM power events, `rt712_sdca_pcm_hw_params()`, and version-specific `rt712_sdca_va_io_init()`/`rt712_sdca_vb_io_init()`.

## Control flow
`rt712_sdca_init()` allocates private data, sets both regmaps cache-only, initializes locks/work and default mute state, registers the main component and DAIs, optionally registers the DMIC component when SDCA quirks expose a SMART_MIC function, and enables runtime PM. Attachment later calls `rt712_sdca_io_init()`, which brings caches online, reads product/version IDs, chooses VA or VB hardware initialization, validates ACPI exposure for VB DMIC, sets interrupt masks, initializes jack support, handles cache bypass/dirty state on reinit, marks hardware initialized, and drops runtime PM. PCM setup maps playback/capture DAIs to SoundWire ports and writes SDCA sample-rate controls for jack codec, mic-array, or amplifier functions.

## Dependencies
The file depends on ASoC component/DAI/DAPM/control APIs, SoundWire stream helpers, SDCA helpers and quirk matching, regmap and MBQ regmap support, runtime PM, delayed work, and `rt712-sdca.h` for hardware constants. It is paired with `rt712-sdca-sdw.c`, which supplies regmaps, SoundWire status, interrupts, and PM cache sync.

## Integration points
The main component driver exposes jack, headset, and speaker controls/routes. A separate DMIC component driver is registered for VB/SMART_MIC cases and exposes four-channel mic-array capture. DAIs include AIF1 for DP1 playback and DP4 capture, AIF2 for DP3 playback, and optional AIF3 for DP8 capture. Jack interrupts are delivered from the SoundWire transport file through cached SDCA interrupt status and delayed work.

## Risks
The file has multiple hardware variants and optional functions; incorrect version or ACPI quirk handling can register the wrong components or program unsupported functions. Jack/button detection depends on interrupt status captured by the transport file and HID owner transitions. Stream setup, DAPM power events, and software mute shadows span headset, DMIC, and amplifier functions, increasing the chance of stale mute or power state after route changes. Version-specific initialization writes many vendor registers and must preserve ordering.

## Test/build signals
Build signals include successful linkage with `rt712-sdca-sdw.c` and SDCA quirk helpers. Runtime validation should cover VA hardware without SMART_MIC, VB hardware with SMART_MIC, expected warning/error paths for mismatched ACPI exposure, playback on DP1/DP3, capture on DP4/DP8, supported rates 44.1/48/96/192 kHz, jack/button reports, speaker EAPD behavior, calibration logs, and clean PM suspend/resume.

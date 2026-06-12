# Research: sources/linux/sound/soc/intel/avs/boards/probe.c

## Purpose
Provides a debug/probe machine driver exposing a compress capture path for AVS data probing.

## Important APIs/data structures
Main APIs are `avs_create_dai_links()` and `avs_probe_mb_probe()`. It creates one DAI link named `Compress Probe Capture` using CPU DAI `Probe Extraction CPU DAI`, dummy codec, and the platform device name as platform component.

## Control flow
Probe allocates a card, creates the single probe link, sets descriptive card names, marks the card fully routed, and registers it deferrably.

## Dependencies
Depends on DEBUG_FS-gated board registration, ASoC dummy codec support, and AVS probe component registration in the parent driver.

## Integration points
`board_selection.c` creates `avs_probe_mb` only under `CONFIG_DEBUG_FS`, then registers the probe component. This card is a vehicle for runtime stream extraction rather than normal user audio playback/capture.

## Risks
The path is debug-facing and depends on firmware/topology support for probe extraction. If enabled accidentally in production configs, it exposes additional data-capture surface through sound devices.

## Test/build signals
Build requires `SND_SOC_INTEL_AVS_MACH_PROBE`, `DEBUG_FS`, and `SND_HWDEP`. Runtime signals are the `AVS PROBE` card and functional compress capture/probe debugfs operations.

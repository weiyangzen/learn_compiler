# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_ti_amp.c

## Purpose
This file supports TI SoundWire amplifier codecs, currently TAS2783-style speaker paths, in the generic SoundWire ASoC machine layer.

## Important APIs/Data Structures
- `TIAMP_SPK_VOLUME_0DB` defines the speaker volume cap.
- `asoc_sdw_ti_amp_initial_settings()` limits `<prefix> Speaker Volume`.
- `asoc_sdw_ti_spk_rtd_init()` adds speaker DAPM routes for TAS2783 instances.
- `asoc_sdw_ti_amp_init()` increments the amp count for playback links.

## Control Flow
The runtime init walks codec DAIs and filters names containing `tas2783`. It maps component prefixes `tas2783-1` through `tas2783-4` to `Left Spk`, `Right Spk`, `Left Spk2`, and `Right Spk2`, builds a route from that speaker widget to `<prefix> SPK`, applies volume limiting, and adds the route.

## Dependencies
Depends on ASoC card, ACPI, DAI, and SoundWire utility declarations. The TAS2783 codec-info entry in `soc_sdw_utils.c` uses these helpers with four-speaker widgets/controls.

## Integration Points
The file links codec-specific SPK widgets to the generic left/right speaker widgets registered by `soc_sdw_utils.c`. Its component string and amp count contribute to machine setup and user-space card profile selection.

## Risks
`asoc_sdw_ti_amp_initial_settings()` logs volume-limit failures but returns zero, so callers cannot detect that failure. Prefix handling is strict; unexpected naming returns `-EINVAL`. Widget buffer sizes are fixed at 16 bytes.

## Test/Build Signals
Runtime validation includes correct routes for one to four TAS2783 amps, volume controls limited at the intended value, and no `unhandled prefix` logs. Build validates exported symbol resolution from codec table entries.

# Research: sources/linux/sound/soc/codecs/audio-iio-aux.c

## Purpose

This platform driver exposes Industrial I/O channels as ALSA SoC auxiliary audio controls and simple DAPM signal paths. It lets device-tree-described IIO channels appear as mixer controls whose values are read from and written to raw IIO channel values.

## Important APIs/Data Structures

- `struct audio_iio_aux_chan` stores one IIO channel, ALSA control name, min/max raw values, and whether the exposed ALSA range is inverted.
- `struct audio_iio_aux` stores the device pointer, channel count, and a flexible array of channel descriptors.
- Mixer callbacks are `audio_iio_aux_info_volsw()`, `audio_iio_aux_get_volsw()`, and `audio_iio_aux_put_volsw()`.
- `audio_iio_aux_add_controls()` creates one ALSA mixer control per IIO channel.
- `audio_iio_aux_add_dapms()` creates per-channel DAPM input, output, and PGA widgets connected by two routes.

## Control Flow

Probe counts `io-channel-names`, allocates the container with one channel descriptor per name, reads the names, optionally reads `snd-control-invert-range`, gets each named IIO channel, stores driver data, and registers an ASoC component.

During component probe, each IIO channel is queried for max/min raw values, min/max are swapped defensively if ordered incorrectly, the initial raw value is written to the min or max end depending on inversion, and then the ALSA control plus DAPM widgets/routes are added.

Control reads call `iio_read_channel_raw()`, normalize the raw value to a zero-based ALSA integer, and optionally invert it. Control writes validate the ALSA value against `max - min`, map it back to the raw IIO range, skip writes when unchanged, and call `iio_write_channel_raw()` when needed.

## Dependencies

The driver depends on platform device probing, firmware/device properties, IIO consumer APIs, ALSA SoC component/control/DAPM APIs, cleanup attributes for scoped allocations, and string helper macros such as `str_on_off()`.

## Integration Points

Device tree supplies `compatible = "audio-iio-aux"`, `io-channel-names`, IIO channel references, and optional `snd-control-invert-range`. ASoC cards can include the resulting component as an auxiliary component. The generated DAPM widgets use channel-name-derived labels (`<name> IN`, `<name> PGA`, `<name> OUT`) for route integration.

## Risks

The static `widgets[3]` and `routes[2]` arrays are reused for registration and depend on ASoC copying their contents immediately; the code comments document this assumption. ALSA control private data points into devm-managed channel descriptors, so controls must not outlive the component. Raw IIO min/max and write support are mandatory; channels without these operations fail component probe. Optional invert-range arrays shorter than the channel list default missing entries to false.

## Test/Build Signals

Build signals include availability of `__free(kfree)` cleanup support and IIO min/max consumer APIs. Runtime signals include successful probe with the expected number of controls, debug logs showing each channel min/max/invert state, `amixer` reads/writes changing raw IIO values, and DAPM graph output showing each generated input-PGA-output route.

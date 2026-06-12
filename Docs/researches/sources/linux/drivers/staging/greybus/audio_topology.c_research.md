# Research: sources/linux/drivers/staging/greybus/audio_topology.c

## Purpose
`audio_topology.c` converts Greybus audio topology blobs into ALSA SoC controls, DAPM widgets, and DAPM routes. It also implements the control callbacks that proxy ALSA get/put and DAPM events to Greybus management operations.

## Important APIs/data structures
- Defines private `struct gbaudio_ctl_pvt` storing control ID, data CPort, access flags, value count, and protocol control info.
- Exports `gbaudio_tplg_parse_data()` and `gbaudio_tplg_release()`.
- Uses `struct gb_audio_topology`, `gb_audio_control`, `gb_audio_widget`, and `gb_audio_route` from Greybus audio protocol definitions.
- Maintains module lookup lists for controls, widget controls, and widgets.

## Control flow
Parsing computes offsets for DAI/control/widget/route sections, creates ALSA controls, creates DAPM widgets and any widget-local controls, maps routes by widget/control IDs, and records jack/button masks. ALSA control callbacks find the owning module from the prefixed control name, runtime-resume the Greybus bundle, call `gb_audio_gb_get_control()` or `gb_audio_gb_set_control()`, and update ALSA values. DAPM widget events map widget names to IDs, enable/disable the Greybus widget, and call `gbaudio_module_update()` for AIF stream sequencing.

## Dependencies
Depends on ALSA SoC control/DAPM APIs, Greybus runtime PM, Greybus audio management helpers from `audio_gb.c`, codec module update from `audio_codec.c`, and shared structures from `audio_codec.h`.

## Integration points
`audio_module.c` calls `gbaudio_tplg_parse_data()` after fetching topology and calls release on disconnect/failure. `audio_codec.c` registers the generated controls/widgets/routes with the component and DAPM context. Greybus firmware provides the topology blob layout consumed here.

## Risks
The parser trusts topology sizes and offsets after basic header arithmetic, so malformed blobs can drive pointer walking through variable-length controls. Names are modified in-place to prefix `GB <dev_id>`, tying later module lookup to string formats. Some DAPM callbacks only support mono behavior for stereo widget controls and warn rather than fully supporting stereo. Error paths free devm allocations manually, which requires care to avoid double-free assumptions.

## Test/build signals
Runtime signals include successfully created ALSA controls/widgets/routes, working mixer and enum control get/put, DAPM widget enable/disable Greybus operations, and jack mask propagation. Build signals are `gb-audio-module.o` linking topology parser symbols.

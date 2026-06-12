# Research: sources/linux/include/sound/hda_codec.h

## Purpose
This header layers the legacy ALSA HDA codec interface on top of the generic `hdac_*` core. It defines the high-level `struct hda_bus`, codec driver registration macros, codec operation callbacks, PCM stream descriptors, codec state, verbs/cache helpers, jack and power-management helpers, and patch/model selection interfaces used by HDA codec drivers.

## Important APIs/Data Structures
Key structures are `struct hda_bus`, `struct hda_codec_driver`, `struct hda_codec_ops`, `struct hda_pcm_ops`, `struct hda_pcm_stream`, `struct hda_pcm`, and `struct hda_codec`. `struct hda_codec` embeds `struct hdac_device`, stores codec model/vendor state, pin configs, amp caches, PCM lists, jack tables, fixup state, and callback hooks. Driver entry points include `hda_codec_driver_register`, `hda_codec_driver_unregister`, `module_hda_codec_driver`, `snd_hda_codec_device_new`, `snd_hda_codec_new`, `snd_hda_codec_configure`, and codec build helpers for controls and PCMs.

## Control Flow
The normal flow is bus creation, codec device creation, driver match by `hda_device_id`, codec `probe`, codec configuration, control/PCM construction, runtime stream open/prepare/cleanup through `hda_pcm_ops`, and power or unsol-event handling through `hda_codec_ops`. Fixups may run at preset, probe, init, build, and free phases. Verb helpers route through the embedded `hdac_device` execution path and its regmap/cache layer.

## Dependencies
The header includes ALSA control, PCM, hwdep, info, HDA core, HDA verbs, and HDA regmap headers. It depends on Linux `refcount`, `mod_devicetable`, mutex/list primitives, and ALSA card/control/PCM types.

## Integration Points
It is the central include for codec patch drivers, generic codec parsers, HDMI codecs, hwdep diagnostics, jack reporting, and the HDA controller bus. `to_hda_bus`, `to_hda_codec`, and `codec_to_hda_codec` bridge generic `hdac_*` objects to the legacy codec layer.

## Risks
The dense bitfields in `struct hda_codec` encode subtle lifetime, power, and probing state. Misordered init/build/free callbacks can leave controls or PCMs referencing stale codec data. Fixup chaining and model aliases are powerful but easy to over-apply to unrelated hardware. Cache flags and lazy power behavior can hide missed wakeups or stale verb state.

## Test/Build Signals
Build signals are compile coverage of codec patch drivers, HDA core objects, and `CONFIG_SND_HDA_*` combinations. Runtime signals include codec probe logs, PCM device creation, mixer control creation, jack unsolicited events, suspend/resume, and hwdep verb access.

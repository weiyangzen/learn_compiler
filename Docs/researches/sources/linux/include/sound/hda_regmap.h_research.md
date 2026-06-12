# Research: sources/linux/include/sound/hda_regmap.h

## Purpose
This header adapts HDA codec verbs and amplifier controls to the Linux regmap abstraction. It provides initialization, raw read/write/update APIs, verb and amp register encoders, and inline helpers for cached verb and amplifier access.

## Important APIs/Data Structures
Core APIs are `snd_hdac_regmap_init`, `snd_hdac_regmap_exit`, `snd_hdac_regmap_add_vendor_verb`, `snd_hdac_regmap_read_raw`, `snd_hdac_regmap_read_raw_uncached`, `snd_hdac_regmap_write_raw`, `snd_hdac_regmap_update_raw`, `snd_hdac_regmap_update_raw_once`, and `snd_hdac_regmap_sync`. Encoding macros include `snd_hdac_regmap_encode_verb`, `snd_hdac_regmap_encode_amp`, and `snd_hdac_regmap_encode_amp_stereo`. Inline helpers cover verb write/update/read and amp read/update operations.

## Control Flow
Codec initialization creates a regmap for the `hdac_device`. Callers encode a node/verb or amp tuple into a synthetic regmap address, then use read/write/update helpers. Raw functions perform the underlying verb transaction while regmap provides caching, update suppression, and synchronization. Vendor verbs can be registered as writable/readable entries.

## Dependencies
The header includes Linux `regmap`, ALSA core, and `sound/hdaudio.h`. It also relies on HDA verb and amplifier field conventions from the surrounding HDA headers.

## Integration Points
`struct hdac_device` contains the regmap pointer and related locks/cache flags referenced by this layer. Codec drivers and HDA parser code use the helpers to avoid open-coded verb transactions for stateful controls.

## Risks
The synthetic register encoding must not collide between verb and amplifier spaces. Cache behavior can be wrong for volatile codec state if callers use cached helpers where uncached reads are required. Vendor verbs must be registered explicitly or regmap access policy may reject them.

## Test/Build Signals
Build signals are successful HDA core and codec compilation with regmap support. Runtime signals include correct mixer state restoration, no stale amp values after resume, successful vendor verb access, and clean regmap sync during power transitions.

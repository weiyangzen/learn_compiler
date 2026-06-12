# Research: sources/linux/sound/hda/common/sysfs.c

## Purpose
This file implements the codec-level sysfs interface for classic ALSA HD-audio codecs. It exposes read-only codec identity, pin configuration, and power accounting attributes, and under reconfiguration options it lets privileged users inject codec metadata, init verbs, pin overrides, hints, and reconfiguration actions.

## Important APIs/Data Structures
- `struct hda_hint` stores a key/value pair in one allocation, with `val` pointing inside the `key` allocation.
- `snd_hda_sysfs_init()` initializes `user_mutex` and reconfiguration arrays on a codec.
- `snd_hda_sysfs_clear()` frees init verbs, hints, and user pin configuration arrays.
- `snd_hda_get_hint()`, `snd_hda_get_bool_hint()`, and `snd_hda_get_int_hint()` export accessors used by codec parser/configuration code.
- `snd_hda_load_patch()` parses firmware patch text when `CONFIG_SND_HDA_PATCH_LOADER` is enabled.
- `snd_hda_dev_attr_groups` is the sysfs attribute group installed on HDA codec devices.

## Control Flow
Attribute show methods fetch the codec with `dev_get_drvdata()`, read fields from `struct hda_codec`, and emit through `sysfs_emit()` or `sysfs_emit_at()`. Pin and reconfiguration arrays are read while holding `codec->user_mutex`. With `CONFIG_SND_HDA_RECONFIG`, store handlers parse numeric values, string names, init verbs, hints, and user pin configurations, then append or replace entries in `snd_array` storage. `clear` resets a codec through `snd_hda_codec_reset()` and clears sysfs-managed state, while `reconfig` resets, reprobes the codec device, and registers the card again. Patch loading scans the firmware buffer line by line, switches parser mode on section tags such as `[codec]`, `[pincfg]`, `[verb]`, `[hint]`, and applies subsequent lines to the selected codec.

## Dependencies
The file depends on ALSA codec structures from `<sound/hda_codec.h>`, HD-audio hwdep support, sysfs device attributes, kernel string parsing helpers, and the generic `snd_array` helpers. Reconfiguration paths depend on codec reset/reprobe/card registration APIs. Patch loading depends on the same parsers used by sysfs stores and on the codec list in `struct hda_bus`.

## Integration Points
Codec devices consume `snd_hda_dev_attr_groups` as their device attribute groups. Codec drivers and parser logic use the exported hint accessors to alter behavior based on user/firmware hints. The Intel PCI controller path can load a patch firmware file and feed it into `snd_hda_load_patch()`. The lifecycle hooks are paired with codec allocation/free paths so sysfs-owned dynamic arrays do not outlive the codec.

## Risks
Most mutable state is guarded by `codec->user_mutex`, but exported `snd_hda_get_hint()` itself does not lock; callers that need stable access should follow the locked wrappers or provide their own serialization. The hint value pointer is interior to the key allocation, so replacement and cleanup must free only the owning key pointer. Reconfiguration can fail if the codec is in use, and partial patch files may silently skip unsupported modes or malformed lines. `MAX_HINTS` caps growth, but injected init verbs and pin configs still rely on array allocation success and valid input.

## Test/Build Signals
The base read-only attributes build with the common HDA codec support. Additional writable attributes require `CONFIG_SND_HDA_RECONFIG`, and firmware patch parsing requires `CONFIG_SND_HDA_PATCH_LOADER`. Useful runtime signals are sysfs reads of codec identity/pin lists, successful writes to `hints` or `user_pin_configs`, successful `reconfig`, and kernel log messages from reset/reprobe failures.

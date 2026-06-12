# Research: sources/linux/sound/hda/common/hda_local.h

## Purpose
`hda_local.h` is the main private/common helper header for HD-audio codec support. It collects mixer-control macros, amp and pin helpers, SPDIF and multi-output declarations, proc/hwdep/sysfs hooks, fixup data structures, power helpers, enum/input mux helpers, HDMI ELD helpers, and local logging macros.

## Important APIs/data structures
- Mixer macros such as `HDA_CODEC_VOLUME*`, `HDA_CODEC_MUTE*`, and `HDA_COMPOSE_AMP_VAL*` encode NID/channel/index/direction/offset metadata into ALSA kcontrol `private_value`.
- Amp APIs include mixer info/get/put/TLV callbacks, raw amp update/init helpers, capability query/override helpers, and vmaster helpers.
- SPDIF/multi-output declarations include `struct hda_multi_out`, digital control creation, SPDIF sharing, and analog/digital prepare/cleanup routines.
- Fixup structures include `struct hda_pintbl`, `struct hda_model_fixup`, `struct hda_fixup`, `struct hda_quirk`, and `struct snd_hda_pin_quirk`.
- Pin helpers define pin-control constants, default-config field extractors, widget-cap accessors, pin-cap query/override, and safe pin-control setters.
- Control tracking uses `struct hda_nid_item`; input selection uses `struct hda_input_mux`.
- PM declarations cover power-save scheduling, amp-list loopback power checks, EAPD power filtering, codec shutdown, and driver init wrapper.
- HDMI helpers define `struct hdmi_eld` and ELD/PCM update APIs.

## Control flow
This header has no top-level runtime flow. It provides inline decoding/validation helpers and declarations implemented mostly by `codec.c`, `proc.c`, `hwdep.c`, and related HDA files. Codec drivers include it to build controls, apply fixups, parse pins, configure streams, and report diagnostics.

## Dependencies
It includes `<sound/pcm_drm_eld.h>` and relies on HDA codec/core types, ALSA control/PCM types, and many AC_* constants from public HDA headers included by users. Configuration-dependent sections are guarded by `CONFIG_SND_HDA_INPUT_BEEP`, `CONFIG_SND_PROC_FS`, `CONFIG_SND_HDA_HWDEP`, and `CONFIG_SND_HDA_RECONFIG`.

## Integration points
- `codec.c` implements most declared helpers and uses the macros for control registration and stream/power support.
- `proc.c` uses amp private-value decoders and print-size constants.
- `hwdep.c` is exposed through `snd_hda_create_hwdep()`.
- `jack.c` uses pin default helpers and pin capability query wrappers.
- Codec patch drivers rely on the fixup, pin, amp, vmaster, SPDIF, and multi-output interfaces.

## Risks
- `private_value` bit packing is ABI-like within the driver; mismatched macros and decoders can target the wrong NID/channel/direction.
- `get_wcaps()` returns 0 for out-of-range NIDs; callers must distinguish invalid widgets from widgets with no caps.
- Several helpers are compile-time stubs depending on configuration, so code paths can disappear silently.
- Fixup chaining has depth and ordering semantics implemented elsewhere; bad tables can apply pins/verbs at the wrong action.
- Pin-control correction intentionally does not validate every HDMI/digital case; callers must use it for the intended analog pin paths.

## Test/build signals
- Build variants should cover proc, hwdep, reconfig, and beep combinations.
- Runtime signals include correct mixer controls, vmaster behavior, fixup selection, pin-control writes, `/proc` output, hwdep creation, and multi-output stream routing.

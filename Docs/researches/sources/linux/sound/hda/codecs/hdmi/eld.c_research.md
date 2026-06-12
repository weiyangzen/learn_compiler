# Research: sources/linux/sound/hda/codecs/hdmi/eld.c

## Purpose

`eld.c` provides generic HDMI ELD helper routines for HD-audio HDMI/DisplayPort codecs. ELD, "EDID Like Data", describes the connected monitor or receiver audio capabilities. This file reads ELD bytes from HDA verbs, exposes procfs read/write helpers when procfs is enabled, and uses parsed ELD SAD information to constrain PCM stream capabilities.

## Important APIs and Data Structures

- `hdmi_get_eld_data()` reads one ELD byte through `AC_VERB_GET_HDMI_ELDD` and returns the raw verb value.
- `snd_hdmi_get_eld_size()` reads the HDMI ELD buffer size using `AC_VERB_GET_HDMI_DIP_SIZE` with `AC_DIPSIZE_ELD_BUF`.
- `snd_hdmi_get_eld()` reads and validates the full ELD buffer into a caller-provided byte array and returns the actual size through `eld_size`.
- `snd_hdmi_print_eld_info()` is available under `CONFIG_SND_PROC_FS`; it prints monitor-present, ELD-valid, codec pin/device/converter NIDs, and parsed ELD information to a proc buffer.
- `snd_hdmi_write_eld_info()` is available under `CONFIG_SND_PROC_FS`; it parses selected writable proc fields and updates `struct hdmi_eld` and nested parsed ELD fields for testing/debugging.
- `snd_hdmi_eld_update_pcm_info()` applies parsed ELD capabilities to an `struct hda_pcm_stream`, intersecting sample rates and formats and lowering maximum bits-per-sample and channel count when the sink is more limited than the codec.

Important structures used by this file are `struct hda_codec`, `struct hdmi_eld`, `struct snd_parsed_hdmi_eld`, `struct snd_cea_sad`, `struct snd_info_buffer`, and `struct hda_pcm_stream`.

## Control Flow

ELD reading begins with `snd_hdmi_get_eld_size()`. If the reported size is zero, the code applies a known workaround by forcing size 128. The size is then validated against `ELD_FIXED_BYTES` and `ELD_MAX_SIZE`; invalid sizes return `-ERANGE`.

`snd_hdmi_get_eld()` loops over every byte index and reads it with `hdmi_get_eld_data()`. Each returned value must have `AC_ELDD_ELD_VALID` set; otherwise the function aborts with `-EINVAL` because the graphics driver may be updating the ELD buffer. The ELD data payload is masked with `AC_ELDD_ELD_DATA`. A zero first byte is also rejected, covering DVI-like or delayed Intel cases where the ELD-valid bit may be set before usable content is visible. On success, the caller receives the complete byte buffer and size.

When procfs support is compiled in, `snd_hdmi_print_eld_info()` prints high-level connection state first and returns early if ELD is not valid. If valid, it delegates parsed ELD details to `snd_print_eld_info()`. `snd_hdmi_write_eld_info()` reads user-provided lines of `name value` pairs, allows updates to selected runtime/debug fields, and intentionally excludes immutable identity/version fields such as monitor name, manufacturer ID, product ID, ELD version, and EDID version.

PCM update flow starts with mandatory basic audio assumptions: 32/44.1/48 kHz, 16-bit little-endian, 2 channels. It then walks each SAD, ORs supported rates, raises channel maximum to the largest advertised channel count, and adds 32-bit container support for LPCM 20-bit or 24-bit audio. Finally it intersects the codec stream's rates/formats with the sink-derived sets and clamps max bits-per-sample and channel maximum.

## Dependencies

The file includes Linux init/allocation headers, ALSA core headers, HDA channel-map and codec headers, and local `hda_local.h`. It depends on HDA verb constants for HDMI ELD access, ELD constants such as `ELD_FIXED_BYTES`, `ELD_MAX_SIZE`, `ELD_MAX_SAD`, and ALSA PCM capability bitmasks.

Procfs helpers depend on `CONFIG_SND_PROC_FS`, `struct snd_info_buffer`, `snd_iprintf()`, `snd_info_get_line()`, and parsed ELD printing support. PCM update depends on parsed SAD fields using CEA audio coding constants such as `AUDIO_CODING_TYPE_LPCM` and sample-bit flags such as `ELD_PCM_BITS_20` and `ELD_PCM_BITS_24`.

## Integration Points

Generic HDMI codec code calls `snd_hdmi_get_eld()` to retrieve raw ELD and then parses it elsewhere into `struct hdmi_eld`. Vendor drivers may provide their own ELD callbacks, but the generic HDMI target links this file directly.

The procfs functions integrate with HDMI codec proc entries so developers can inspect and, for selected fields, override ELD state. `snd_hdmi_eld_update_pcm_info()` integrates sink capabilities into ALSA PCM stream setup so user space sees constraints that match the connected monitor or receiver.

## Risks

ELD reads race with graphics-driver updates. The function aborts when `AC_ELDD_ELD_VALID` is absent, relying on callers to retry later. If callers do not retry or debounce hotplug correctly, valid displays may appear to lack audio temporarily.

The zero-size workaround forces 128 bytes for known broken hardware. This can recover valid systems but could also trigger repeated invalid-byte reads on hardware that genuinely exposes no ELD.

The first-byte zero rejection handles DVI and delayed ELD data, but it means a transient read can fail even with ELD-valid set. Timing-sensitive systems need repoll behavior.

Procfs write support is intentionally permissive for debug fields. It can create ELD states that do not match hardware, so it should not be treated as normal hardware validation.

`snd_hdmi_eld_update_pcm_info()` only narrows existing codec stream capabilities. If the stream starts with missing rates/formats, ELD cannot add them back after intersection. It also treats all audio-capable sinks as supporting basic stereo audio.

## Test and Build Signals

Build signals include successful compilation as part of `snd-hda-codec-hdmi.o` and conditional compilation with and without `CONFIG_SND_PROC_FS`.

Runtime signals include successful ELD size reads, valid-byte loops without `-EINVAL`, correct retry behavior during hotplug, accurate procfs ELD output, and PCM constraints that match receiver SADs. Tests should include zero-size ELD workaround hardware, invalid ELD byte handling, first-byte-zero behavior, LPCM 20/24-bit SADs, multichannel SADs, and sinks with limited sample-rate support.

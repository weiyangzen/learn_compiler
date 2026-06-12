# Research: sources/linux/sound/hda/codecs/hdmi/atihdmi.c

## Purpose

`atihdmi.c` implements AMD/ATI-specific HD-audio HDMI/DisplayPort codec support on top of the generic HDMI codec layer. It supplies AMD/ATI private HDA verbs, emulates ELD data on hardware that does not expose standard ELD, configures HDMI audio InfoFrame channel allocation, handles AMD channel mapping quirks, manages HBR and ramp-rate behavior, and registers the AMD/ATI HDMI codec driver.

## Important APIs and Data Structures

Key macros identify AMD hardware capabilities and private verbs:

- `is_amdhdmi_rev3_or_later(codec)` detects AMD codec revision 3 or newer for vendor ID `0x1002aa01`.
- `has_amd_full_remap_support(codec)` currently aliases revision-3-or-later detection.
- `ATI_VERB_*` constants define AMD/ATI-specific pin and converter verbs for channel allocation, downmix info, multichannel slot mapping, HBR control, ramp rate, audio descriptors, sink info, speaker allocation, and audio/video delay.
- `enum ati_sink_info_idx` defines indices for vendor sink-info reads used during ELD emulation.

Important functions include:

- `get_eld_ati()` builds a baseline ELD buffer by reading AMD/ATI speaker allocation, sink info, audio descriptors, and audio/video delay.
- `atihdmi_pin_get_eld()` is the generic HDMI operation that delegates to `get_eld_ati()`.
- `atihdmi_pin_setup_infoframe()` writes the HDMI channel allocation to AMD/ATI hardware.
- `atihdmi_paired_chmap_validate()`, `atihdmi_paired_chmap_cea_alloc_validate_get_type()`, and `atihdmi_paired_cea_alloc_to_tlv_chmap()` implement pre-rev3 paired-channel mapping constraints.
- `atihdmi_pin_set_slot_channel()` and `atihdmi_pin_get_slot_channel()` program and read HDMI slot to stream-channel mappings.
- `atihdmi_pin_hbr_setup()` enables or disables High Bit Rate audio when supported.
- `atihdmi_setup_stream()` applies AMD ramp-rate policy before delegating stream setup to the generic HDMI layer.
- `atihdmi_init()` calls generic HDMI init, clears downmix info, enables single-channel remap mode on full-remap hardware, and enables automatic runtime PM.
- `atihdmi_probe()` calls generic HDMI probe, installs AMD-specific operation callbacks, adjusts converter capabilities, enables link-down-at-suspend, and initializes audio component integration.

Driver registration uses `struct hda_codec_ops atihdmi_codec_ops`, an HDA device ID table for AMD/ATI codec IDs, and `module_hda_codec_driver(atihdmi_driver)`.

## Control Flow

Probe starts in `atihdmi_probe()`. It first delegates baseline setup to `snd_hda_hdmi_generic_probe()`, then marks static PCM mapping, replaces selected generic HDMI operations with AMD-specific callbacks, and installs channel-map slot accessors. For older hardware without full remap support, it also overrides CEA allocation validation and TLV channel-map conversion with paired-channel implementations.

After callback installation, probe expands converter capabilities because AMD/ATI converters do not advertise all supported properties. Each converter is forced to support up to 8 channels, supported rates, supported formats, and at least 24-bit samples. The global channel-map maximum is also raised to 8. Probe then allows link-down suspend behavior and registers DRM audio component callbacks that map pins to graphics ports.

Runtime init calls `snd_hda_hdmi_generic_init()` first. It then iterates every HDMI pin, writes zero downmix info, and, on revision-3-or-newer codecs, switches multichannel mode to single-channel remapping. Runtime PM is enabled through `codec->auto_runtime_pm`.

ELD retrieval follows an AMD emulation flow. `get_eld_ati()` reads speaker allocation and fails if absent. It initializes a baseline ELD buffer, marks CEA-861D version, stores speaker allocation and DisplayPort type, optionally reads sink identity and monitor name on rev3+ hardware, loops over supported audio coding types to append SADs, handles separate LPCM stereo rate masks, computes audio sync delay when valid, writes SAD count and ELD length, and returns the final size.

Channel mapping splits by hardware generation. Rev3+ hardware supports full remapping, so slot programming can write the requested slot/channel directly. Pre-rev3 hardware works in paired mode with an automatic FC/LFE swap. The set/get and validation helpers normalize slots to even pairs and reject mappings that cannot be represented safely.

Stream setup optionally writes `ATI_VERB_SET_RAMP_RATE` on rev3+ hardware. Non-PCM formats disable ramp-up/down by setting ramp rate to zero, then generic HDMI stream setup programs the normal HDA stream.

## Dependencies

The file depends on Linux allocation/module helpers, unaligned little-endian writes, ALSA core/TLV headers, `sound/hdaudio.h`, `sound/hda_codec.h`, and local headers `hda_local.h` and `hdmi_local.h`.

It depends heavily on generic HDMI infrastructure declared outside this file: `struct hdmi_spec`, `struct hdmi_spec_per_pin`, `struct hdmi_spec_per_cvt`, `get_pin()`, `get_cvt()`, `snd_hda_hdmi_generic_probe()`, `snd_hda_hdmi_generic_init()`, `snd_hda_hdmi_generic_remove()`, PCM/control build callbacks, unsolicited-event handling, suspend/resume, audio component helpers, generic stream setup, channel-map helpers, and ELD constants.

It imports the `SND_HDA_CODEC_HDMI` namespace, reflecting its dependence on shared HDMI codec symbols.

## Integration Points

The AMD/ATI driver is selected by `CONFIG_SND_HDA_CODEC_HDMI_ATI` and built from this file by the HDMI Makefile. Kconfig selects generic HDMI support, which provides the core implementation that this file customizes.

The main integration point is `spec->ops` and `spec->chmap.ops`: AMD-specific functions are plugged into the generic HDMI codec flow for ELD, InfoFrame setup, HBR, stream setup, slot channel programming, and channel-map validation. The file also integrates with DRM audio components through `struct drm_audio_component_audio_ops`, pin-to-port mapping, and audio component bind/unbind/ELD-notify callbacks.

The HDA codec core integrates through `atihdmi_codec_ops` and the AMD/ATI HDA codec ID table. Module metadata declares the supported codec IDs and the HDMI namespace import.

## Risks

ELD emulation depends on AMD private verb behavior. Missing speaker allocation or audio descriptors returns errors and prevents valid sink capability reporting. Sink description length is bounded, but incorrect hardware data can still produce incomplete monitor names or SAD lists.

Pre-rev3 paired-channel mapping is restrictive. The validation path rejects unsupported odd/even companion mappings, and slot programming may skip odd-slot disables to avoid breaking paired output. Mistakes in FC/LFE swap or pair normalization would produce wrong channel ordering.

The probe path force-expands converter capabilities because hardware under-reports them. This is necessary for AMD/ATI behavior but risks advertising unsupported capabilities if applied to an unexpected codec ID or revision.

HBR setup only succeeds when the hardware reports `ATI_HBR_CAPABLE`; requesting HBR otherwise returns `-EINVAL`. Non-PCM ramp-rate handling is rev3+ specific and could affect receiver behavior if the format flag is wrong.

`WARN_ON(dev_id != 0)` appears in multiple callbacks. This driver assumes single-device-per-pin behavior for these operations, so future multi-device extensions would need careful revision.

## Test and Build Signals

Build signals include successful compilation of `snd-hda-codec-atihdmi.o`, successful linkage against generic HDMI symbols, and correct module namespace import. The HDA device table should expose AMD/ATI IDs `0x1002793c`, `0x10027919`, `0x1002791a`, and `0x1002aa01`.

Runtime signals include successful generic HDMI probe/init, valid emulated ELD contents, correct monitor speaker/SAD exposure, working channel allocation InfoFrames, correct 8-channel playback, HBR enablement for capable receivers, and correct behavior across pre-rev3 paired mapping and rev3+ full remap hardware.

Suspend/resume and runtime-PM tests should verify `link_down_at_suspend`, `auto_runtime_pm`, audio component bind/unbind, ELD notify, and stream setup with both PCM and non-PCM formats.

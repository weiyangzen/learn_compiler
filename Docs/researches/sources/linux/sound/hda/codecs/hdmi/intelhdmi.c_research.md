# Research: sources/linux/sound/hda/codecs/hdmi/intelhdmi.c

## Purpose
Implements Intel HDMI/DisplayPort HD-audio codec support by layering Intel platform fixups, i915 audio-component notification, port mapping, silent stream support, and Haswell-plus routing workarounds on top of the generic HDMI parser.

## Important APIs/Data Structures
- Module parameter `enable_silent_stream` controls silent stream behavior, defaulting from `CONFIG_SND_HDA_INTEL_HDMI_SILENT_STREAM`.
- Model IDs distinguish HSW, GLK, ICL, TGL, ADLP, BYT, and CPT families.
- Intel vendor verbs `INTEL_GET_VENDOR_VERB` and `INTEL_SET_VENDOR_VERB` control DP 1.2 and enabling all pins/converters.
- `intel_audio_ops` provides DRM audio component callbacks: `pin2port` and `pin_eld_notify`.
- `i915_set_silent_stream()` implements `spec->ops.silent_stream` for KAE or i915-triggered silent streams.
- `intelhdmi_codec_ops` uses generic HDMI build/init/remove paths but overrides probe, suspend, resume, and power-state handling.

## Control Flow
- Probe first requires i915 audio-component binding; without it the codec is marked skip-probe and returns `-ENODEV`.
- Family-specific probe functions configure vendor NID, DP MST support, port maps, device-entry count, display power control, runtime PM, and generic op overrides.
- Haswell-plus initialization enables all pins/converters, enables DP 1.2, installs stream setup and pin/converter fixup overrides, optionally enables silent streams, then parses the codec and registers the i915 notifier.
- ELD notification maps an i915 port/pipe to pin/device id, updates BCLK, and delegates presence reporting to the generic HDMI code.
- Stream setup verifies D0 power, temporarily disables KAE if needed, calls generic stream setup, and restores KAE around active playback.
- Suspend/resume detect active KAE silent streams and preserve/reprogram keep-alive state when necessary.

## Dependencies
- Depends on generic HDMI helpers from `hdmi.c`, the ALSA HDA core, `sound/hda_i915.h`, and DRM audio component binding provided by the graphics side.
- Uses HDA regmap vendor-verb caching for DP 1.2 enablement.
- Platform routing assumptions depend on Intel codec vendor IDs and per-generation pin-to-port maps.

## Integration Points
- Registers an HDA codec driver for many Intel HDMI codec IDs from IbexPeak through Nova Lake-era IDs.
- Calls `snd_hda_hdmi_setup_drm_audio_ops()` and `snd_hdac_acomp_register_notifier()` to connect HDA hotplug handling to i915.
- Overrides `spec->ops.setup_stream`, `pin_cvt_fixup`, and `silent_stream` to keep generic HDMI control flow but repair Intel-specific routing and power behavior.

## Risks
- If i915 audio-component binding is unavailable, Intel HDMI probing intentionally fails and generic fallback is suppressed.
- Port-map tables and `dev_num` values must match hardware generations; wrong mapping can send ELD notifications to the wrong virtual pin.
- Silent-stream support interacts with runtime PM and graphics power wells; GLK explicitly disables one path to avoid deadlock.
- Converter-sharing mitigation rewrites other pins' connection selectors and must preserve selected MST device entries.
- Haswell D0 and vendor-verb sequencing is required to avoid hardware communication errors.

## Test/Build Signals
- Build signal: module imports `SND_HDA_CODEC_HDMI` and links to generic HDMI exports.
- Runtime signals: Intel HDMI PCMs appear only with i915 binding, hotplug events arrive through the notifier, and DP MST device entries map to the correct PCMs.
- Power-management signals: suspend/resume with active KAE silent stream restores stream IDs and `AC_DIG3_KAE`; playback after S3 should not become silent from shared converter routing.

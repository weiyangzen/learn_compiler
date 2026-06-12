# Research: sources/linux/sound/hda/common/bind.c

## Purpose

`bind.c` binds HDA codec devices to legacy HDA codec drivers, handles codec driver registration, forwards unsolicited events, and provides generic-driver fallback when no vendor-specific driver claims a codec.

## Important APIs and Data Structures

- `hda_codec_match()` compares a codec's `probe_id` or vendor ID plus optional revision ID against a driver's `struct hda_device_id` table and stores the matching preset.
- `snd_hda_codec_set_name()` updates the HD-audio chip name and ALSA card mixer name.
- `hda_codec_driver_probe()`, `hda_codec_driver_remove()`, and `hda_codec_driver_shutdown()` are the driver-core callbacks installed for HDA codec drivers.
- `__hda_codec_driver_register()` and `hda_codec_driver_unregister()` export registration helpers around `struct hda_codec_driver`.
- `snd_hda_codec_configure()` registers the codec device if needed, requests a matching codec module, and falls back to generic or generic-HDMI binding.
- `request_codec_module()`, `codec_bind_module()`, `codec_bind_generic()`, and `is_likely_hdmi_codec()` implement module autoloading and fallback detection.

## Control Flow

Configuration starts in `snd_hda_codec_configure()`. If the codec is not registered, it registers the HDAC device. It then tries to bind an exact vendor driver through module request and `device_attach()`. If no preset appears, it checks whether the codec looks like HDMI/DP and tries the generic HDMI codec; otherwise it tries the generic analog codec. Once a driver probes successfully, `codec->configured` is set.

Probe initializes the codec name, regmap, module reference, vendor probe callback, PCM records, controls, and final card registration when probing happens after bus registration. Remove disconnects PCMs and jack tables, waits for PCM users, synchronizes power references, calls the vendor remove callback, cleans codec state, clears the preset, and drops the module reference. Unsolicited events are ignored during shutdown or suspend/resume and otherwise forwarded to the bound driver's handler.

## Dependencies

The file depends on Linux driver core, module loading, runtime PM state, ALSA core, HDA bus type, codec cleanup/build helpers, regmap initialization, jack table helpers, and optional generic HDMI/generic codec modules controlled by `CONFIG_SND_HDA_CODEC_HDMI` and `CONFIG_SND_HDA_GENERIC`.

## Integration Points

Vendor files such as `sigmatel.c` and `via.c` register `struct hda_codec_driver` instances through `module_hda_codec_driver()`, which ultimately uses these exported registration paths. The HDA bus uses the installed match and unsolicited-event callbacks. The generic parser modules are reached through the fallback `probe_id` values `HDA_CODEC_ID_GENERIC_HDMI` and `HDA_CODEC_ID_GENERIC`.

## Risks

Binding order and module references are critical: a failed probe must call vendor cleanup and `module_put()` exactly once. Generic fallback can mask missing vendor modules if detection is too broad. HDMI detection relies on widget capabilities and assumes all outputs are digital with no audio inputs; uninitialized widget caps are explicitly treated as HDMI-like for one ASoC/i915 failure mode. Remove waits for PCM references, so leaked references can block unbind.

## Test and Build Signals

Build signals are exported symbols resolving for codec drivers and successful module builds. Runtime signals include vendor codec modules auto-loading from modaliases, codec names appearing in ALSA mixer names, successful fallback to generic codecs when no vendor driver exists, no unsolicited-event callbacks during suspend/shutdown, and clean unbind without PCM reference hangs.

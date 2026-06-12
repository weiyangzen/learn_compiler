# Research: sources/linux/sound/hda/common/proc.c

## Purpose
`proc.c` implements the read-only `/proc/asound/.../codec#N` diagnostic dump for HD-audio codecs. It prints codec identity, PCM and amp capabilities, GPIO state, widget topology, pin defaults and controls, digital converter state, power state, connection lists, DP-MST device entries, and optional processing coefficients.

## Important APIs/data structures
- Module parameter `dump_coef` controls processing coefficient dumping: auto, disabled, or enabled.
- `param_read()` forces uncached parameter reads for diagnostic freshness.
- Printer helpers cover widget names, controls by NID, PCM devices, amp caps/values, PCM rates/bits/formats, jack default fields, pin caps/controls, volume knobs, audio converters, digital converters, power states, unsolicited tags, processing caps, connection lists, GPIO, DP-MST connections/devices, and codec identity.
- `print_codec_info()` is the main proc read callback.
- `snd_hda_codec_proc_new()` registers the proc entry named `codec#<addr>`.

## Control flow
Codec initialization calls `snd_hda_codec_proc_new()`. When userspace reads the proc entry, `print_codec_info()` powers the codec for access, prints core information and default AFG capabilities, prints GPIO and optional codec hook output, then iterates every widget node under the audio function group.

For each node, it prints widget capability flags, associated controls/PCMs, raw connection information, amp capabilities and live values, widget-type-specific data, unsolicited and power state, delay, DP-MST device list for pins, cached in-driver connection differences, processing coefficients when allowed, and optional codec-specific widget hook output.

## Dependencies
The file depends on ALSA proc/info support, public HDA codec APIs, and local `hda_local.h`. It calls many codec helpers from `codec.c`, including connection cache APIs, DP-MST device helpers, pin config reads, amp private-value decoders, and `snd_print_pcm_bits()`.

## Integration points
- Registered from `codec.c` during codec device creation.
- `codec->proc_widget_hook` allows codec-specific drivers to append diagnostics per function group or widget.
- DP-MST output integrates with `snd_hda_get_devices()`, device select helpers, and raw connection reads.
- Control and PCM tracking arrays populated by `codec.c` are rendered by `print_nid_array()` and `print_nid_pcms()`.

## Risks
- The proc read performs many hardware verb reads and can perturb timing or expose hardware quirks while diagnostics are collected.
- Processing coefficient dumping is explicitly racy because coefficient index is shared hardware state and other code can change it concurrently.
- DP-MST connection printing temporarily changes device select and restores it; errors in restoration could affect active HDMI/DP behavior.
- Large or unusual codecs can produce long proc output and many hardware accesses.
- The dump uses uncached reads for parameters, while also comparing against cached in-driver connection lists; differences can be expected after overrides.

## Test/build signals
- Build requires `CONFIG_SND_PROC_FS` to use this implementation rather than the stub.
- Runtime signals include creation of `codec#N` proc entries, readable dumps with codec identity and nodes, correct rendering of pin defaults and controls, DP-MST device lists on capable codecs, and optional coefficient output according to `dump_coef`.

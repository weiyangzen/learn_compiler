# Research: sources/linux/sound/hda/codecs/hdmi/hdmi.c

## Purpose
Implements the generic HDMI and DisplayPort HD-audio codec driver and the shared helper routines used by vendor HDMI codec drivers. It discovers converter and pin widgets, creates HDMI PCMs, exposes ELD and channel-map controls, handles hotplug/ELD updates, programs audio infoframes, manages HBR and stream setup, and optionally integrates with DRM audio component notification.

## Important APIs/Data Structures
- Module parameters: `static_hdmi_pcm`, `enable_acomp`, and `enable_all_pins` tune ELD-based PCM constraints, audio-component binding, and forced pin exposure.
- `struct hdmi_spec`, `struct hdmi_spec_per_pin`, `struct hdmi_spec_per_cvt`, and `struct hdmi_pcm` come from `hdmi_local.h` and hold all runtime parser state.
- Exported generic entry points include `snd_hda_hdmi_generic_alloc()`, `snd_hda_hdmi_parse_codec()`, `snd_hda_hdmi_generic_probe()`, `snd_hda_hdmi_generic_build_pcms()`, `snd_hda_hdmi_generic_build_controls()`, `snd_hda_hdmi_generic_init()`, suspend/resume/remove helpers, PCM prepare/cleanup, ELD notification, audio-component setup, and `snd_hda_hdmi_setup_stream()`.
- `generic_ops` supplies ALSA HDA PCM callbacks: open, close, prepare, and cleanup.
- `generic_standard_hdmi_ops` supplies default operations for ELD read, infoframe setup, HBR setup, and stream setup; vendor drivers override fields in `spec->ops`.
- `snd_hda_id_generichdmi[]` registers generic HDMI codec IDs, including Loongson, Silicon Image, VIA, Chrontel, Glenfly, Intel legacy IDs, and the generic fallback ID.

## Control Flow
- Probe allocates `struct hdmi_spec`, initializes arrays and channel-map ops, parses codec widgets, initializes per-pin locks/work/proc entries, and leaves codec ops to build PCMs and controls.
- Parsing first discovers digital audio output converters, then HDMI/DP pin widgets; MST codecs allocate one virtual pin per device entry, while non-MST codecs allocate one virtual pin per physical pin.
- PCM build creates one playback PCM per usable converter/pin pair, bounded by `pcm_rec[8]`; controls create jack objects, SPDIF controls, ELD byte controls, initial presence checks, and channel-map controls.
- PCM open validates the stream, chooses a free converter, binds the converter to a pin when available, assigns SPDIF controls, applies ELD-derived PCM restrictions unless disabled, and sets runtime hardware limits.
- PCM prepare fixes pin/converter routing, syncs display audio rate when audio component support is active, writes channel maps and infoframes, enables dynamic pin output if needed, and calls the selected stream setup op.
- Hotplug handling uses unsolicited events or audio-component callbacks to sense presence, read ELD, parse ELD data, attach/detach PCMs in dynamic mapping mode, notify controls and jacks, and repoll invalid ELDs with delayed work.
- Audio-component binding switches jack detection between HDA unsolicited events and DRM notifier callbacks; bind/unbind toggles `use_acomp_notifier`, relaxed resume, and unsolicited-enable programming.

## Dependencies
- Depends on the ALSA HDA core, HDA generic parser helpers, HDA jack helpers, HD-audio controller stream helpers, HDMI ELD and channel-map helpers, PCI quirk lookup, runtime PM, and optional procfs.
- Uses DRM audio component APIs through `sound/hda_i915.h` and `snd_hdac_acomp_*` helpers when `CONFIG_SND_HDA_COMPONENT` and module options allow it.
- Vendor codec modules depend on its exported `SND_HDA_CODEC_HDMI` namespace symbols.

## Integration Points
- Provides the default `hda_codec_driver` for generic HDMI codecs via `module_hda_codec_driver(generichdmi_driver)`.
- Supplies shared implementation used by Intel, NVIDIA, Tegra, and simple/legacy HDMI files in this directory.
- Reports monitor state through ALSA jack objects, exposes ELD through PCM controls and procfs entries, and exposes channel maps through `snd_hdac_add_chmap_ctls()`.
- Coordinates with graphics drivers through DRM audio component callbacks for ELD notification and audio-rate synchronization.

## Risks
- Dynamic PCM-to-pin binding is stateful and lock-sensitive; missed detach/attach paths can stale `pcm_bitmap`, `pcm_in_use`, jack state, or ELD control metadata.
- ELD parsing and repolling tolerate transient invalid data, but repeated invalid ELD can delay jack correctness.
- Infoframe programming assumes correct connection type, speaker allocation, channel map, and vendor workarounds; wrong values can produce silent or misrouted HDMI audio.
- MST device-entry handling depends on valid device-select operations and worst-case allocation on Intel fixup paths.
- Audio-component notifier transitions must reprogram unsolicited events correctly or hotplug may be lost.

## Test/Build Signals
- Build signal: the object must export symbols in namespace `SND_HDA_CODEC_HDMI` and register the generic HDA codec driver.
- Runtime signals: HDMI/DP PCMs appear, ELD controls report monitor ELD bytes, jack state changes on hotplug, channel-map controls work, and playback programs stream/converter/pin state.
- Regression signals: suspend/resume preserves or restores ELD state, converter routing, dynamic pin output, and active playback; audio-component systems should avoid unnecessary codec resume for jack checks.

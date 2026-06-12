# Research: sources/linux/sound/hda/codecs/hdmi/tegrahdmi.c

## Purpose
Implements NVIDIA Tegra HDMI/DisplayPort HD-audio codec support by using the generic HDMI parser and notifying the Tegra HDMI driver of audio format changes through vendor scratch-register verbs.

## Important APIs/Data Structures
- Model IDs `MODEL_TEGRA` and `MODEL_TEGRA234` distinguish pre-DP-MST Tegra codecs from newer MST-capable designs.
- Vendor verbs `NVIDIA_GET_SCRATCH0`, `NVIDIA_SET_SCRATCH0_BYTE*`, and `NVIDIA_SET_HOST_INTR` write audio format and trigger information for the HDMI side.
- `tegra_hdmi_pcm_prepare()` and `tegra_hdmi_pcm_cleanup()` wrap generic HDMI PCM callbacks to set or invalidate the scratch-register format.
- `tegra_hdmi_build_pcms()` replaces the generic playback stream prepare/cleanup callbacks after generic PCM creation.
- NVIDIA-style channel-map validation helpers are installed for Tegra HDMI channel-map behavior.

## Control Flow
- Probe allocates generic HDMI state; Tegra234-style models enable DP MST, dynamic pin output, and host-interrupt trigger control.
- `tegra_hdmi_init()` parses codecs, enables digital conversion on all discovered converters, initializes per-pin state, adjusts depop delay, installs channel-map validation, and enables the NVIDIA DP workaround.
- During PCM prepare, generic HDMI stream and infoframe setup runs first; on success, the HDA stream format is written to scratch registers and marked valid.
- During PCM cleanup, the scratch format is invalidated before the generic stream cleanup.
- On older Tegra, toggling a scratch bit triggers HDMI-side interrupt; on Tegra234 and later, writing `NVIDIA_SET_HOST_INTR` triggers it.

## Dependencies
- Depends on generic HDMI exports, ALSA HDA codec helpers, and Tegra/NVIDIA vendor-defined codec verbs.
- Uses generic HDMI build controls, init, unsolicited event, suspend, and resume.
- Newer DP MST designs depend on converter-context scratch registers instead of audio-function-group scratch registers.

## Integration Points
- Registers `tegrahdmi_driver` for Tegra30 through newer SoC HDMI/DP codec IDs.
- Integrates the HDA audio codec with the Tegra HDMI display driver by communicating stream format changes via scratch registers.
- Shares NVIDIA channel-map and DP-infoframe assumptions with `nvhdmi.c`.

## Risks
- Scratch-register layout and trigger semantics differ before and after Tegra234; using the wrong NID or trigger path can leave HDMI unaware of format changes.
- `hda_find_pcm_by_type()` assumes generic PCM records are indexed compatibly with `spec->num_pins`.
- Duplicate channel-map hook assignments are harmless but signal copy/paste fragility.
- Format invalidation must run on cleanup to prevent stale HDMI-side audio configuration.

## Test/Build Signals
- Build signal: module imports `SND_HDA_CODEC_HDMI` and registers Tegra HDA codec IDs.
- Runtime signals: PCM prepare writes a valid format to scratch registers, cleanup invalidates it, Tegra234 paths trigger host interrupts with verb `0xf80`, and generic HDMI ELD/jack/control behavior still works.

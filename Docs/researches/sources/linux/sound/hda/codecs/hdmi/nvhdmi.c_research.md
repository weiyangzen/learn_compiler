# Research: sources/linux/sound/hda/codecs/hdmi/nvhdmi.c

## Purpose
Implements NVIDIA HDMI/DisplayPort codec support for generic and legacy NVIDIA GPU codecs using the shared generic HDMI parser with NVIDIA-specific channel-map validation, DP infoframe workaround, dynamic pin output, and optional DRM audio-component binding.

## Important APIs/Data Structures
- Model IDs `MODEL_GENERIC` and `MODEL_LEGACY` select audio-component-enabled generic probing or generic parser probing without component binding.
- `nvhdmi_chmap_cea_alloc_validate_get_type()` marks two-channel CA 0 as fixed and otherwise permits remappable allocations only when channel counts match.
- `nvhdmi_chmap_validate()` rejects non-FL/FR maps for stereo CA 0.
- `nvhdmi_audio_ops` supplies NVIDIA port mapping and generic audio-component bind/unbind/ELD notify callbacks.
- `snd_hda_id_nvhdmi[]` lists many NVIDIA GPU HDMI/DP codec IDs.

## Control Flow
- Generic probe allocates HDMI state, enables DP MST, parses the codec, initializes per-pin state, enables dynamic pin output, installs NVIDIA channel-map hooks, enables the NVIDIA DP workaround, marks link-down-at-suspend, and initializes audio-component binding.
- Legacy probe runs `snd_hda_hdmi_generic_probe()` and applies the same dynamic pin, channel-map, DP workaround, and suspend-link behavior without component registration.
- Codec ops reuse generic HDMI remove/init/build/unsolicited/suspend/resume paths.

## Dependencies
- Depends on generic HDMI helpers and exported `SND_HDA_CODEC_HDMI` symbols.
- Uses ALSA HDA channel-map infrastructure and DRM audio component callbacks for generic models.
- Assumes a simple NVIDIA pin-to-port mapping where port is `pin_nid - 4`.

## Integration Points
- Registers `nvhdmi_driver` for NVIDIA HDMI/DP codec IDs.
- Integrates with the generic HDMI audio-component helper through `snd_hda_hdmi_acomp_init()`.
- Installs NVIDIA-specific channel-map validation into `spec->chmap.ops`.

## Risks
- The pin/port mapping assumption must match the supported codec families.
- Legacy models lack audio-component notification and rely on HDA unsolicited events.
- Stereo channel-map validation intentionally rejects non-FL/FR mappings for CA 0; incorrect assumptions can reject user-visible layouts.
- Dynamic pin output changes pin power/output state around playback and must match hardware expectations.

## Test/Build Signals
- Build signal: module imports `SND_HDA_CODEC_HDMI`.
- Runtime signals: NVIDIA codecs expose HDMI/DP PCMs, DP hotplug updates ELD through either audio component or unsolicited events, and stereo channel maps remain fixed for CA 0.
- Suspend/resume signal: `link_down_at_suspend` should avoid stale link state after system sleep.

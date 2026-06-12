# Research: sources/linux/drivers/gpu/drm/xlnx/zynqmp_dp_audio.c

## Purpose
Adds optional ASoC audio support for the ZynqMP DisplayPort subsystem, including PCM constraints, DAI operations, audio clock setup, DP audio metadata, and component registration.

## Important APIs/Data Structures
`struct zynqmp_dpsub_audio` stores the subsystem pointer, audio MMIO base, DAI driver array, component driver, and enabled flag. Public APIs are `zynqmp_audio_init()` and `zynqmp_audio_uninit()` when audio config is enabled.

## Control Flow
Initialization maps audio resources, prepares DAI/component data, registers a DMAengine PCM and component, and links audio to `dpsub->audio`. `dp_dai_hw_params()` validates channels/sample width/rate, computes clock needs, programs DP audio channel count and N/M values, writes channel status/metadata, and enables audio. `dp_dai_hw_free()` disables audio and releases the running state.

## Dependencies
The file depends on ALSA SoC, generic DMAengine PCM, clocks, display register definitions, and DP audio helpers from `zynqmp_dp.c`.

## Integration Points
The platform subsystem calls audio init/uninit around DRM setup. The audio code programs both display audio registers and DP transmitter audio registers, bridging ASoC stream setup to DisplayPort audio packets.

## Risks
Audio depends on optional clocks and correct sample-rate-to-clock relationships. Invalid channel counts, unsupported formats, or clock failures prevent stream setup. Audio enable must stay synchronized with DP video/link state.

## Test/Build Signals
Build requires `CONFIG_DRM_ZYNQMP_DPSUB_AUDIO`, SND, SND_SOC, and DMAengine PCM. Runtime signals include component/PCM registration, successful hw_params, clock-rate programming, and audible DP audio.

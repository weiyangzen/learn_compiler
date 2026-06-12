# Research: sources/linux/sound/soc/amd/acp/acp-i2s.c

## Purpose
This file implements common ASoC CPU DAI operations for AMD ACP I2S controllers used by the newer common ACP driver stack. It programs I2S format, TDM slots, clock divisors, stream parameters, trigger state, and stream startup validation.

## Important APIs and Data Structures
- `asoc_acp_cpu_dai_ops` is exported in the `SND_SOC_ACP_COMMON` namespace and provides `.startup`, `.hw_params`, `.prepare`, `.trigger`, `.set_fmt`, and `.set_tdm_slot`.
- `acp_set_i2s_clk()` programs clock divisor fields for ACP variants.
- `acp_i2s_set_fmt()` validates supported DAI format/master settings.
- `acp_i2s_set_tdm_slot()` configures slot masks, slot count, and slot width.
- `acp_i2s_hwparams()` maps ALSA sample format, rate, channels, stream direction, and DAI ID into ACP register programming.
- `acp_i2s_trigger()` starts, stops, pauses, resumes, and drains playback/capture paths.

## Control Flow
Machine/platform code registers CPU DAIs using the exported ops. Startup validates stream use and ties the substream to ACP runtime state. `set_fmt` and `set_tdm_slot` establish bus format before streams run. `hw_params` computes resolution, channel count, clock divisors, and FIFO/DMA settings for the selected ACP I2S instance. Prepare restores or primes hardware state. Trigger toggles transmitter/receiver enablement according to ALSA trigger commands.

## Dependencies
The file depends on common ACP structures and register definitions from `amd.h`/ACP common headers, ASoC DAI APIs, PCM params, and exported common helpers from `acp-legacy-common.c` for restoring I2S parameters.

## Integration Points
Platform-generation drivers and machine drivers in the common ACP stack consume `asoc_acp_cpu_dai_ops` to expose ACP I2S CPU DAIs. It coordinates with common PCM/PDM platform code through shared `struct acp_chip_info` and stream-private runtime data.

## Risks
The code has variant-specific register fields for ACP6.3 and earlier layouts, so DAI ID or chip-version mismatches can program wrong dividers. TDM slot handling affects channel routing and can break multi-codec machine drivers. Trigger sequencing must stay consistent with DMA/FIFO state restored by common helpers.

## Test and Build Signals
Build requires `CONFIG_SND_SOC_AMD_ACP_I2S`. Runtime signals include successful DAI registration, supported format negotiation, correct BCLK/LRCLK generation, working trigger start/stop for playback and capture, and stream recovery after suspend/resume.

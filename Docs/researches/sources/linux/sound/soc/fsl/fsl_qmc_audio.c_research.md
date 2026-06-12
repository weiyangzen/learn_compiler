# Research: sources/linux/sound/soc/fsl/fsl_qmc_audio.c

## Purpose

`fsl_qmc_audio.c` implements an ALSA SoC audio component over Freescale QUICC Engine QMC transparent channels. It creates dynamic DAIs from child device-tree nodes, maps ALSA PCM buffers to QMC read/write submissions, constrains PCM formats/channels to available timeslots, and starts/stops QMC channels through DAI triggers.

## Important APIs/Data Structures

- `struct qmc_dai` holds one logical DAI, including ID/name, TX/RX timeslot counts, available/used QMC channel counts, and the `struct qmc_chan` array.
- `struct qmc_audio` owns the device, DAI count, parsed DAI data, and dynamically allocated `snd_soc_dai_driver` array.
- `struct qmc_dai_prtd` is per-substream runtime data tracking buffer position, per-channel DMA address window, period sizing, channel count, substream pointer, and selected `qmc_dai`.
- PCM component ops implement open/close, `hw_params`, trigger, pointer, `pcm_new`, and OF DAI-name translation.
- QMC callbacks `qmc_audio_pcm_write_complete()` and `qmc_audio_pcm_read_complete()` resubmit periods and notify ALSA.
- DAI constraints are split into interleaved and non-interleaved modes, with rules relating sample format physical width, channel count, frame bits, and access mode.

## Control Flow

Probe counts available child nodes, allocates DAI/private arrays, and parses each child. Parsing reads `reg`, builds a DAI name, obtains `fsl,qmc-chan` phandles, verifies QMC transparent mode, checks consistent TX/RX timeslot counts and frame sample rates across channels, enforces channel ordering by timeslot masks, and fills DAI playback/capture channel limits, format masks, fixed rates, and ops.

PCM open installs hardware limits and allocates `qmc_dai_prtd`. DAI startup attaches the parsed `qmc_dai` and chooses interleaved constraints when only one QMC channel is available or non-interleaved constraints when multiple QMC channels are available. Component `hw_params` records buffer geometry and splits the DMA buffer across logical QMC channels. DAI `hw_params` configures QMC channel parameters for capture and stores used-channel counts for trigger.

On PCM trigger start, the component queues two read or write periods to keep QMC fed. Completion advances the logical period pointer, wraps at buffer end, submits the next QMC transfer, and calls `snd_pcm_period_elapsed()`. DAI trigger start starts all used QMC channels; stop/suspend/pause stops and sometimes resets them.

## Dependencies

The file depends on ASoC component/DAI APIs, ALSA PCM constraints, DMA mapping, device tree child parsing, platform driver support, and QMC APIs from `<soc/fsl/qe/qmc.h>`.

## Integration Points

- Device tree compatible is `fsl,qmc-audio`; each child node becomes one DAI and uses `fsl,qmc-chan` phandles.
- `of_xlate_dai_name` maps a phandle argument ID to the generated DAI name for machine-card bindings.
- QMC transparent channel APIs provide channel discovery, information queries, timeslot masks, parameter setting, submit callbacks, start/stop, and reset.
- The component allocates managed 32-bit DMA buffers sized at 64 KiB.

## Risks

Format constraints intentionally reject little-endian formats and require physical widths that fit exactly in timeslot-derived channel width; incorrect machine-card expectations can produce no valid format. Interleaved mode uses one QMC channel for all audio channels, while non-interleaved mode uses one QMC channel per ALSA channel, so access constraints must match buffer layout. Completion callbacks resubmit immediately and do not deeply handle submit errors after stream start. Stop/reset error handling returns the first error but continues cleanup. This snapshot shows duplicated braces/conditions in the non-interleaved constraint and DAI parse paths, indicating a compile-syntax risk in this source copy.

## Test/Build Signals

Build signals include QMC core API availability and ASoC component compilation. Runtime signals include successful child parsing, fixed sample rates matching QMC frame rates, valid format/channel masks from timeslot counts, clean start/stop of every used QMC channel, monotonic ALSA pointer advancement, period callbacks at expected cadence, and no read-completion length mismatch messages.

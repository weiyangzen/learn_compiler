# Research: sources/linux/sound/soc/sof/intel/hda-pcm.c

## Purpose
This file implements PCM-facing HDA DSP operations for SOF: stream format selection, ALSA hardware parameter programming, application pointer acknowledgement through SPIB, trigger forwarding, pointer reporting, stream open constraints, and stream close.

## Important APIs and Data Structures
- `hda_dsp_get_mult_div()` maps sample rates to HDA `SDnFMT` base/divider/multiplier fields.
- `hda_dsp_get_bits()` maps sample widths to HDA `SDnFMT` bit-depth fields.
- `hda_dsp_pcm_hw_params()` programs `hdac_stream` format, buffer, period, wakeup behavior, and stream tag output.
- `hda_dsp_pcm_ack()` writes SPIB from ALSA `appl_ptr` when rewinds are disabled.
- `hda_dsp_pcm_open()` allocates an HDA stream and installs ALSA constraints.
- Module parameters `always_enable_dmi_l1`, `disable_rewinds`, and `force_pause_support` tune runtime behavior.

## Control Flow
On open, the code finds the SOF PCM for the DAI link, adjusts runtime feature bits for rewinds, pause support, and DMI L1 compatibility, allocates a host DMA stream through `hda_dsp_stream_get()`, and applies period alignment and count constraints. During `hw_params`, it binds the ALSA substream to the HDA stream, computes the HDA format when DSP-less mode is not selected, copies buffer and period sizes, calls `hda_dsp_stream_hw_params()`, toggles SPIB depending on rewind policy, and reports the stream tag to platform parameters.

Trigger operations are delegated to `hda_dsp_stream_trigger()`. Pointer reads prefer firmware IPC position when available and otherwise use HDA position registers through `hda_dsp_stream_get_position()`. Close releases the stream tag and clears `runtime->private_data`.

## Dependencies
This file depends on ALSA PCM runtime structures, `pcm_params` helpers, SOF audio lookup (`snd_sof_find_spcm_dai()`), HDA stream helpers from `hda-stream.c`, and `struct sof_intel_hda_dev` state from `hda.h`. Tracepoints from `trace/events/sof_intel.h` record pointer events.

## Integration Points
The functions are exported in `SND_SOC_SOF_INTEL_HDA_COMMON` and are wired into platform DSP ops through common HDA ops and DAI driver setup. They bridge ALSA/ASoC PCM callbacks to lower-level HDA stream programming. Their stream tags and `no_ipc_position` fields are consumed by firmware IPC, topology components, and platform stream setup.

## Risks
Incorrect format computation can produce invalid HDA stream formats, especially in DSP-less mode where codec-required link formats are expected to be preserved. DMI L1 and pause-support policy is tightly tied to xrun avoidance and D0i3 compatibility. The local source contains a duplicated function-parameter line in `hda_dsp_pcm_open()`, which would be a build-breaking syntax issue if this exact file is compiled. SPIB acknowledgement assumes a valid `spib_addr` and sane buffer size.

## Test and Build Signals
Build coverage should catch the duplicated declaration and missing exported prototypes. Runtime validation includes PCM open/close stress, pause/release behavior on capture, no-rewind playback with `.ack`, DSP-less S16/S32 format constraint checks, pointer monotonicity, and xrun testing around initial DSP burst-size period constraints.

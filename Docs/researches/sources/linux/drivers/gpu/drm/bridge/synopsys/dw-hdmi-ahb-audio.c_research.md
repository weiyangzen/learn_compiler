# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi-ahb-audio.c

## Purpose
`dw-hdmi-ahb-audio.c` implements an ALSA PCM playback driver for the DesignWare HDMI AHB audio DMA block, written for the i.MX6 DW-HDMI integration. It creates a sound card and feeds hardware DMA periods after converting userspace PCM/IEC958 samples into the register format expected by the HDMI block.

## Important APIs/Data Structures
- `struct dw_hdmi_audio_data` from `dw-hdmi-audio.h` provides base registers, IRQ, parent `dw_hdmi`, and ELD callback.
- `struct snd_dw_hdmi` owns the ALSA card/PCM, DMA staging buffers, current substream, channel status table, reformat callback, and runtime DMA offsets.
- `default_hdmi_channel_config[]` maps 2-8 channels to HDMI channel configuration and CEA channel allocation values.
- `snd_dw_hdmi_ops` implements ALSA PCM open, close, hw_params, hw_free, prepare, trigger, pointer, and page callbacks.

## Control Flow
Probe validates the hardware revision, allocates an ALSA card, creates one playback PCM, installs PCM ops, preallocates a DMA buffer, and registers the card. `open` applies ELD-derived constraints, rate limits, buffer bounds, clears FIFO state, configures interrupt polarity/masking, requests the shared IRQ, and unmutes DMA done interrupts. `hw_params` allocates or grows the vmalloc userspace buffer, while `prepare` programs sample rate, channel count/allocation, DMA threshold, burst mode, and chooses a sample reformatter. `trigger(START)` initializes offset state, starts the first DMA period, and enables parent HDMI audio; `trigger(STOP)` stops DMA and disables parent HDMI audio. The IRQ acknowledges DMA status, reports period elapsed, and queues the next period under the spinlock.

## Dependencies
The file depends on ALSA core/PCM APIs, IEC958 helpers, PCM DRM ELD constraints, Linux IRQ and vmalloc APIs, relaxed MMIO byte writes, and parent DW-HDMI audio helper functions declared by `drm/bridge/dw_hdmi.h`.

## Integration Points
The driver is a platform driver named `dw-hdmi-ahb-audio`; parent DW-HDMI code supplies `dw_hdmi_audio_data` as platform data. It uses parent callbacks to set sample rate, channel count, channel allocation, and to enable/disable HDMI audio. Userspace sees an ALSA PCM device rather than an ASoC HDMI codec device.

## Risks
The implementation only supports hardware revisions `0x0a` and `0x1a`; other revisions fail probe. The pointer callback reports the next programmed period offset rather than exact DMA position because byte-wise 32-bit position reads are racy. Period size is capped at 8192 bytes due to a hardware erratum. Suspend/resume code is compiled out with `IS_NOT_BROKEN`, so PM behavior is intentionally incomplete. Sample reformatting and IEC958 channel-status generation must remain consistent with ALSA runtime format/channel settings.

## Test/Build Signals
Build signals require `CONFIG_DRM_DW_HDMI_AHB_AUDIO`, `SND`, PCM, ELD, and IEC958 support. Runtime signals include revision rejection, IRQ request failures, ALSA card/PCM registration, playback at supported rates from 32 kHz to 192 kHz, 2-8 channel channel-allocation behavior, IEC958 and S24 formats, and repeated start/stop cycles without DMA underrun or stale IRQs.

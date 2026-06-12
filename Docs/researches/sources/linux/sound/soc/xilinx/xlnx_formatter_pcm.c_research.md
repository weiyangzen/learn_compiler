# Research: sources/linux/sound/soc/xilinx/xlnx_formatter_pcm.c

## Purpose

`xlnx_formatter_pcm.c` implements the PCM platform component for the Xilinx audio formatter IP. It manages MM2S playback and S2MM capture channels, IRQ-driven period elapsed notifications, buffer address/period programming, sysclk-derived playback ratios, and AES channel-status reporting for capture conversion modes.

## Important APIs/Data Structures

- `struct xlnx_pcm_drv_data` stores MMIO base, channel presence flags, IRQs, active substreams, AXI clock, and sysclk.
- `struct xlnx_pcm_stream_param` stores per-open stream MMIO offset, interleaving, transfer mode, channel limit, and buffer size.
- `xlnx_pcm_hardware` advertises interleaved/block/batch pause/resume PCM support, S8/S16_LE/S24_LE, 2 channels, 8-192 kHz, and aligned period/buffer limits.
- `xlnx_asoc_component` registers component callbacks: set_sysclk, open, close, hw_params, trigger, pointer, and pcm_new.
- MM2S/S2MM IRQ handlers acknowledge IOC and call `snd_pcm_period_elapsed()`.

## Control Flow

Probe enables the AXI-Lite clock, maps registers, reads core configuration to detect MM2S/S2MM channels, resets present channels, disables IRQs, requests named IRQs, stores driver data, and registers the ASoC component.

Open rejects absent directions, allocates per-stream data, decodes formatter mode/channel limit from `XLNX_AUD_CORE_CONFIG`, applies hardware constraints, and enables IOC IRQs. `hw_params()` validates channel count, programs playback FS multiplier when sysclk is set, optionally parses AES channel status for capture, writes buffer address, data width, active channel count, period config, and bytes per channel. Trigger toggles DMA enable. Pointer reads transfer count and converts bytes to frames. Close resets the channel, disables IRQs, and frees stream data.

## Dependencies

The driver depends on Linux clocks, MMIO, platform resources, named IRQs, ALSA SoC component APIs, PCM params, and IEC958 AES constants from `<sound/asoundef.h>`.

## Integration Points

It registers as component `xlnx_formatter_pcm` for device-tree compatible `xlnx,audio-formatter-1.0`. A linked DAI driver can call `.set_sysclk` to set `adata->sysclk`, and ASoC PCM runtime uses this component as the platform side. Named IRQ resources must be `irq_mm2s` and/or `irq_s2mm` depending on core configuration bits.

## Risks

Open error paths after `kzalloc_obj()` can return without freeing `stream_data` if a later constraint call fails. `hw_params()` ORs data width and active channel fields into `XLNX_AUD_CTRL` without first clearing those fields, so repeated parameter changes may leave stale bits. The hardware table advertises 2 channels while `ch_limit` is decoded dynamically, which may underrepresent multichannel hardware. Trigger ignores unknown commands and returns success unless the switch falls through without a default error.

## Test/Build Signals

Runtime signals include successful AXI clock enable, channel reset within about 100 ms, IRQ registration for present channels, ALSA open constraints enforcing 64-byte period/buffer alignment, period elapsed interrupts on IOC, pointer progress through `XLNX_AUD_XFER_COUNT`, and valid `sysclk / rate` divisibility for playback.

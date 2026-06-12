# Research: sources/linux/sound/soc/meson/aiu-fifo-i2s.c

## Purpose
This file implements the AIU I2S FIFO DAI-specific operations. It specializes the shared AIU FIFO helper with I2S memory offsets, PCM hardware constraints, FIFO block size, I2S buffer reset, physical-width mode programming, and interrupt periodicity.

## Important APIs and Data Structures
`fifo_i2s_pcm` describes the playback PCM capabilities: interleaved mmap-capable playback, AIU formats, 2-8 channels, 5512-192000 Hz, 256-byte minimum period, and a 1 MiB maximum buffer. The exported functions/objects are `aiu_fifo_i2s_dai_probe()` and `aiu_fifo_i2s_dai_ops`.

Important local functions are `aiu_fifo_i2s_trigger()`, `aiu_fifo_i2s_prepare()`, and `aiu_fifo_i2s_hw_params()`.

## Control Flow
DAI probe first calls the shared `aiu_fifo_dai_probe()` to allocate `struct aiu_fifo`, then fills I2S-specific fields: `fifo_i2s_pcm`, `AIU_MEM_I2S_START`, 256-byte FIFO block, I2S pclk, and I2S IRQ.

Prepare initializes the shared memory FIFO, then toggles `AIU_MEM_I2S_BUF_CNTL_INIT`. `hw_params` holds the I2S block, sets DMA window through the shared helper, selects 16-bit or 32-bit physical memory mode, sets IRQ cadence from period bytes divided by FIFO block size, forces left/right behavior, and releases hold. Trigger resets the fast I2S path and synchronizes before delegating to the shared FIFO trigger.

## Dependencies
The file depends on ASoC DAI/PCM parameter APIs, common clock APIs, bitfield helpers, `aiu.h`, and `aiu-fifo.h`.

## Integration Points
`aiu.c` assigns these ops to the `I2S FIFO` DAI. The shared AIU CPU component pointer callback uses `aiu_fifo_pointer()` for this FIFO. DAPM routes connect `I2S FIFO Playback` to the I2S encoder and optionally to the SPDIF source mux.

## Risks
Unsupported physical widths fail during `hw_params`; advertised AIU formats must continue to resolve to 16- or 32-bit physical width. Period bytes must be compatible with the 256-byte FIFO block or startup constraints reject the stream. Register programming order around HOLD and buffer init is hardware-sensitive.

## Test and Build Signals
Build signals include AIU module compilation with shared FIFO helpers. Runtime signals include I2S FIFO DAI probe setting DMA data, startup enforcing block-size constraints and requesting the I2S IRQ, period interrupts at the expected cadence, correct pointer updates, and working playback through the I2S encoder.

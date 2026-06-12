# Research: sources/linux/sound/soc/meson/aiu-fifo-spdif.c

## Purpose
This file implements the AIU SPDIF FIFO DAI-specific operations. It specializes the shared AIU FIFO helper for IEC958 memory registers, DCU FIFO control, linear PCM mode, period-byte interrupt configuration, and SPDIF FIFO start/stop sequencing.

## Important APIs and Data Structures
`fifo_spdif_pcm` describes stereo playback with AIU formats, 5512-192000 Hz, mmap/interleaved support, and a 1 MiB maximum buffer. The exported functions/objects are `aiu_fifo_spdif_dai_probe()` and `aiu_fifo_spdif_dai_ops`.

Important local functions are `fifo_spdif_trigger()`, `fifo_spdif_prepare()`, `fifo_spdif_hw_params()`, and `fifo_spdif_dcu_enable()`.

## Control Flow
DAI probe calls the shared FIFO allocation helper and fills SPDIF-specific data: PCM hardware descriptor, `AIU_MEM_IEC958_START`, one-byte FIFO block accounting, SPDIF pclk, and SPDIF IRQ.

Prepare initializes the shared memory FIFO and toggles `AIU_MEM_IEC958_BUF_CNTL_INIT`. `hw_params` configures DMA boundaries through `aiu_fifo_hw_params()`, programs DDR/linear mode, selects 16-bit or 32-bit physical width, writes bytes-per-frame/period interrupt count to `AIU_IEC958_BPF`, and disables auto-disable/sync-head behavior for uncompressed PCM. Trigger delegates FIFO enable/disable to the shared helper, then enables or disables the SPDIF DCU FIFO.

## Dependencies
The file depends on ASoC DAI/PCM parameter APIs, common clock APIs, `aiu.h`, and `aiu-fifo.h`.

## Integration Points
`aiu.c` assigns these ops to the `SPDIF FIFO` DAI. `SPDIF FIFO Playback` feeds the AIU SPDIF source mux, which then feeds the SPDIF encoder. Shared FIFO callbacks provide pointer, IRQ, startup/shutdown, and DMA buffer allocation behavior.

## Risks
The code accepts only 16- and 32-bit physical widths. `fifo->fifo_block` is set to 1 while the local PCM minimum block is 8, so shared constraints and period-byte programming must remain consistent. DCU enable follows shared FIFO trigger success; mismatched sequencing can leave one side running while the other is stopped.

## Test and Build Signals
Build signals include AIU module compilation. Runtime signals include successful SPDIF FIFO DAI probe, IRQ registration on startup, period elapsed callbacks based on `AIU_IEC958_BPF`, correct uncompressed PCM settings in `AIU_IEC958_DCU_FF_CTRL`, and clean DCU disable on stop/pause/suspend.

# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_h264.c

## Purpose
This file implements Cedrus H.264 stateless decode register programming, SRAM table setup, interrupt handling, side-buffer allocation, and codec callbacks.

## Important APIs/Data Structures
The exported `cedrus_dec_ops_h264` supplies `irq_clear`, `irq_disable`, `irq_status`, `setup`, `start`, `stop`, and `trigger`. Local structures include `enum cedrus_h264_sram_off` and packed `struct cedrus_h264_sram_ref_pic`. Driver-side state uses H.264 fields in `struct cedrus_ctx` and `struct cedrus_buffer`.

## Control Flow
`cedrus_h264_start()` allocates picture, neighbor, and optional large-frame deblock/intra-prediction buffers. `cedrus_h264_setup()` enables the engine, writes auxiliary buffer addresses, scaling lists, DPB frame lists, reference lists, prediction weights, SPS/PPS/slice registers, source bitstream addresses, and interrupt enables. `cedrus_h264_trigger()` starts slice decode. IRQ status maps decode/data-request bits to error and slice-complete to success. `cedrus_h264_stop()` frees per-context and per-capture-buffer MV-column allocations.

## Dependencies
It depends on V4L2 H.264 stateless controls, vb2 DMA-contig source/capture buffers, Cedrus MMIO helpers, and register definitions in `cedrus_regs.h`.

## Integration Points
`cedrus_video.c` selects `cedrus_dec_ops_h264` for `V4L2_PIX_FMT_H264_SLICE`. `cedrus_dec.c` supplies H.264 controls in `struct cedrus_run`. `cedrus_hw.c` uses H.264 mode bits for both H.264 and VP8.

## Risks
The bitstream skip path documents unreliable `VE_H264_VLD_OFFSET`, so it manually flushes bits and busy-waits. Per-buffer MV-column allocation depends on DPB timestamp matching and buffer lifetime. Large-frame buffer formulas include FIXME notes and hardware-derived assumptions.

## Test/Build Signals
Build requires H.264 stateless control definitions. Runtime signals include successful `start_streaming`, H.264 slice requests completing with `VB2_BUF_STATE_DONE`, no watchdog timeout, and correct behavior across reference frames and field/MBAFF cases.

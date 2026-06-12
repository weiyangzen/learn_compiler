# Research: sources/linux/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_hw.c

## Purpose
Implements the MediaTek JPEG decoder hardware helper and per-core platform driver. It derives decoder parameters from parsed JPEG metadata, programs decoder registers, handles decoder interrupts and timeouts, and registers `mediatek,mt8195-jpgdec-hw` child hardware blocks with the master JPEG device.

## Important APIs/Data Structures
Exports `mtk_jpeg_dec_fill_param`, `mtk_jpeg_dec_get_int_status`, `mtk_jpeg_dec_enum_result`, `mtk_jpeg_dec_set_config`, `mtk_jpeg_dec_reset`, and `mtk_jpeg_dec_start`. It consumes `struct mtk_jpeg_dec_param`, `struct mtk_jpeg_bs`, `struct mtk_jpeg_fb`, and master/core types from `mtk_jpeg_core.h`, plus local color signatures such as `MTK_JPEG_COLOR_420`.

## Control Flow
Parameter flow computes source color, output fourcc, MCU geometry, DMA grouping, strides, and component sizes. Runtime configuration writes bitstream, destination, stride, DU, quantization, and pause registers, then `mtk_jpeg_dec_start` triggers hardware. IRQ flow clears interrupt status, maps it to a decode result, resets on underflow/overflow/bitstream error, marks source done, queues destination completion in frame order, releases runtime PM and clocks, and wakes the master scheduler.

## Dependencies
Depends on V4L2 mem2mem/videobuf2 buffer APIs, Linux clocks, IRQs, runtime PM, I/O register access, and register offsets from `mtk_jpeg_dec_reg.h`. It also depends on master-device queues, `hw_param`, and done-queue state defined outside this file.

## Integration Points
The probe path attaches each hardware decoder to the parent JPEG master through `master_dev->dec_hw_dev[]` and `reg_decbase[]`. The exported helpers are used by the JPEG core scheduling path and the parser.

## Risks
Alignment checks only log and do not stop register writes. Ordered destination completion relies on `frame_num`/`last_done_frame_num` consistency. Error IRQs still mark destination done after reset, which can hide corrupted output unless upper layers inspect status. 34-bit address extension handling must stay consistent with the variant.

## Test/Build Signals
Build requires the JPEG driver objects, V4L2 mem2mem, runtime PM, and the expected DT child node. Useful signals are successful probe, IRQ registration, decode completion payload sizes matching `comp_size[]`, and timeout work returning buffers with `VB2_BUF_STATE_ERROR`.

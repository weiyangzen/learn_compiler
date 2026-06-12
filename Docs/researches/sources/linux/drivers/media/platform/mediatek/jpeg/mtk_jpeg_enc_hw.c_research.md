# Research: sources/linux/drivers/media/platform/mediatek/jpeg/mtk_jpeg_enc_hw.c

## Purpose
Implements MediaTek JPEG encoder hardware programming and the per-core platform driver for `mediatek,mt8195-jpgenc-hw`.

## Important APIs/Data Structures
Exports reset/start helpers, file-size query, source/destination setup, and parameter setup: `mtk_jpeg_enc_reset`, `mtk_jpeg_enc_get_file_size`, `mtk_jpeg_enc_start`, `mtk_jpeg_set_enc_src`, `mtk_jpeg_set_enc_dst`, and `mtk_jpeg_set_enc_params`. Uses `struct mtk_jpeg_enc_qlt` to map requested quality to hardware codes.

## Control Flow
Setup writes source DMA addresses, destination/stall/EXIF offsets, image dimensions, block count, stride, quality, YUV format, EXIF mode, and restart interval. Start enables interrupt and engine bits. IRQ flow clears encoder interrupt status, reports unexpected statuses, computes output payload from DMA pointer delta, marks source done, completes destination buffers in frame order, disables clock/runtime PM, and notifies the master scheduler.

## Dependencies
Depends on V4L2/videobuf2 DMA-contig buffers, runtime PM, clocks, IRQs, register offsets in `mtk_jpeg_enc_hw.h`, and shared JPEG context/master structures.

## Integration Points
Probe attaches encoder hardware to the parent through `master_dev->enc_hw_dev[]` and `reg_encbase[]`. Core scheduling code uses the exported helpers to program jobs.

## Risks
34-bit file-size computation and extension register writes are variant-sensitive. The destination extension write uses `addr_ext + size`, so width of the extension value deserves review. Unknown IRQs still proceed as done. Completion ordering depends on context frame counters.

## Test/Build Signals
Successful probe, IRQ registration, and `/dev/video*` encode jobs are the main signals. Runtime tests should verify NV12/NV21 and packed 422 paths, EXIF offset mode, restart intervals, high DMA addresses, and payload size correctness.

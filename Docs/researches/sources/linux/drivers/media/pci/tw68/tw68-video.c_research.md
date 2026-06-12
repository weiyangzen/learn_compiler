# Research: sources/linux/drivers/media/pci/tw68/tw68-video.c

## Purpose
`tw68-video.c` implements the V4L2 analog capture interface for TW68xx cards. It handles supported pixel formats, TV norms, crop/scale programming, vb2 queue operations, RISC DMA buffer chaining, controls, ioctls, and video interrupt completion.

## Important APIs/data structures
Important tables are `formats[]` mapping V4L2 fourcc values to hardware color formats and `tvnorms[]` mapping V4L2 standards to decoder/scaler register values. Important functions include `tw68_video_init1()`, `tw68_video_init2()`, `tw68_set_tvnorm_hw()`, `tw68_video_start_dma()`, `tw68_irq_video_done()`, `tw68_queue_setup()`, `tw68_buf_prepare()`, `tw68_buf_queue()`, `tw68_start_streaming()`, and `tw68_stop_streaming()`. The file defines V4L2 file/ioctl ops, vb2 ops, and controls for brightness, contrast, saturation, hue, color killer, and chroma AGC.

## Control flow
Probe-time control setup happens in `tw68_video_init1()`. Video-device setup happens in `tw68_video_init2()`, which chooses PAL/BGR24/720x576/interlaced defaults, initializes the vb2 DMA-SG queue, and registers the video node. Userspace format calls clamp dimensions and field mode, then store the selected format in `struct tw68_dev`. Buffer preparation allocates a RISC program matching the selected field layout. Buffer queueing chains DMA programs by patching jumps. Stream start programs scale/crop, points hardware at the first RISC program, clears interrupts, and enables DMA/FIFO. On `TW68_DMAPI`, `tw68_irq_video_done()` removes the completed buffer, timestamps it, assigns field/sequence metadata, and returns it to vb2.

## Dependencies
The file depends on V4L2, videobuf2 DMA-SG, local register definitions, local state in `tw68.h`, and `tw68_risc_buffer()` from `tw68-risc.c`.

## Integration points
`tw68-core.c` calls `tw68_video_init1()` during hardware init and `tw68_video_init2()` after IRQ registration. The core IRQ handler delegates video status to `tw68_irq_video_done()`. Userspace integrates through V4L2 capture ioctls, read/mmap/userptr/dmabuf streaming, controls, input selection, standard selection, and optional advanced debug register access.

## Risks
DMA buffer chaining relies on atomic single-word jump patching and correct active-list locking. Format changes may not affect already queued buffers, as noted in comments. Scale calculations depend on TV norm and field mode and can produce bad capture if width/height bounds are changed incorrectly. FIFO overflow handling toggles FIFO state and logs only at debug level. Advanced debug ioctls permit raw register access when enabled.

## Test/build signals
Build signals are successful linkage with vb2 DMA-SG and RISC helpers. Runtime validation includes enumerating formats/inputs, changing standards and formats, streaming with at least two buffers, correct image size/field ordering, working controls, interrupt-driven buffer completion, and clean streamoff returning queued buffers with error state.

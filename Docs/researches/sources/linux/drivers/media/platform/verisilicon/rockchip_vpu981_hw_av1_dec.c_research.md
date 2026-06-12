# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_vpu981_hw_av1_dec.c

## Purpose
This file implements RK3588 VPU981 AV1 stateless decoding and post-processing for the Hantro framework. It manages AV1 reference state, coherent work buffers, CDF probability tables, film grain data, tile metadata, loop filters, restoration/superres/CDEF settings, input/output DMA addresses, and hardware start/completion.

## Important APIs/Data Structures
- `rockchip_vpu981_av1_dec_init()` allocates AV1 coherent buffers for global motion, tile info, film grain, input/output probability tables, and tile scratch memory.
- `rockchip_vpu981_av1_dec_exit()` frees those buffers and tile-column buffers.
- `rockchip_vpu981_av1_dec_run()` is the codec run callback.
- `rockchip_vpu981_av1_dec_done()` updates stored CDFs after decode.
- `rockchip_vpu981_postproc_ops` exposes `.enable` and `.disable` for VPU981 post-processing.
- `struct hantro_av1_dec_hw_ctx`, `struct hantro_av1_dec_ctrls`, `struct av1cdfs`, `struct mvcdfs`, `struct rockchip_av1_film_grain`, and `frame_refs[]` are central state carriers.

## Control Flow
Init zeros AV1 state, allocates fixed coherent buffers, initializes default CDFs, and prepares a tile scratch buffer. Each run calls `hantro_start_prepare_run()`, loads AV1 sequence, tile-group, frame, and optional film-grain controls, reallocates tile-column buffers if tile column count or frame size requires it, validates the source buffer, drops stale references, and records the current frame by timestamp. The run pipeline then writes codec parameters, global motion models, tile info, reference frames and scaling/sign-bias data, segmentation, loop filter, picture dimensions/superres, CDEF, loop restoration, film grain, probability tables, base decode configuration, output addresses, input stream address/length, and finally the decode enable bit. Completion updates CDF state from the hardware output probability table unless frame-end CDF updates are disabled.

## Dependencies
The file depends on V4L2 stateless AV1 controls, Hantro context and register helpers, `rockchip_vpu981_regs.h`, common AV1 entropy/film-grain helpers exposed elsewhere in the driver, vb2 DMA buffer access, coherent DMA allocation, and kernel allocation helpers. It also uses Hantro decoded-buffer metadata to store AV1 chroma and motion-vector offsets.

## Integration Points
`rockchip_vpu_hw.c` wires this backend into `rk3588_vpu981_codec_ops` for `HANTRO_MODE_AV1_DEC` and installs `rockchip_vpu981_postproc_ops` in the RK3588 VPU981 variant. The VPU981 IRQ handler in `rockchip_vpu_hw.c` observes `AV1_REG_INTERRUPT_DEC_RDY_INT`, clears the interrupt, gates the clock, and completes the Hantro job.

## Risks
The init function returns immediately on later allocation failures without freeing earlier allocations, so error-path leaks are a focused risk. AV1 reference indexing is complex; missing or invalid frame refs can affect scaling, sign bias, temporal motion vectors, and output buffer selection. Film grain allocates several temporary kernel buffers per run when enabled and falls back by warning on allocation failure. Tile-column reallocation depends on frame height, bit depth, and tile columns; underestimating sizes would corrupt hardware work buffers. Superres and global-motion math use fixed-point rounding, so off-by-one changes are risky.

## Test/Build Signals
Build signals include successful compilation with V4L2 AV1 control definitions and the Rockchip AV1 entropy/film-grain helper symbols. Runtime signals include successful AV1 frame decode on RK3588, correct reference refresh/CDF behavior across inter frames, working film grain and postproc outputs for NV12/NV15/P010, and clean AV1 interrupt completion.

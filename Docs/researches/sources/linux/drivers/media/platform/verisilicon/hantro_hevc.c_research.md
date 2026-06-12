# Research: sources/linux/drivers/media/platform/verisilicon/hantro_hevc.c

## Purpose
`hantro_hevc.c` provides common HEVC decoder state management independent of the G2 register programming. It allocates coherent auxiliary buffers, validates SPS/format compatibility, manages internal reference slots by POC, and handles tile-buffer reallocation based on PPS tile columns.

## Important APIs/Data Structures
- Module parameter `hevc_use_compression` controls reference-frame compression when supported by configuration and postprocessing needs.
- `hantro_hevc_ref_init()`, `hantro_hevc_get_ref_buf()`, and `hantro_hevc_add_ref_buf()` manage the internal `ref_bufs`, `ref_bufs_poc`, and `ref_bufs_used` slots in `ctx->hevc_dec`.
- `hantro_hevc_dec_prepare_run()` fetches decode/scaling/SPS/PPS controls, validates SPS against tiled output constraints, and reallocates tile buffers as needed.
- `hantro_hevc_dec_init()` allocates tile-size and scaling-list buffers and initializes reference tracking.
- `hantro_hevc_dec_exit()` frees tile, scaling-list, filter, SAO, and BSD coherent buffers.

## Control Flow
Init zeroes the HEVC hardware context, allocates a maximum tile-size buffer and scaling-list buffer, initializes references, and sets compression use based on module/config and postprocessor needs. Each run applies request controls, validates required controls, checks NV12_4L4 dimensions against SPS alignment, grows per-tile filter/SAO/BSD buffers if the PPS uses more tile columns than previously allocated, and returns to the G2 run file for register programming. Exit frees all allocated buffers.

## Dependencies
It depends on DMA coherent allocation, V4L2 HEVC stateless controls, `hantro.h`, and `hantro_hw.h`. It is tightly coupled to `hantro_g2_hevc_dec.c`, which consumes the allocated buffers and reference-slot metadata.

## Integration Points
- G2 HEVC decode calls `hantro_hevc_dec_prepare_run()` before programming registers.
- Postprocessor sizing in `hantro_postproc.c` consults `ctx->hevc_dec.use_compression`.
- Format negotiation must keep `ctx->dst_fmt`, `ctx->ref_fmt`, bit depth, and tiled formats consistent with HEVC SPS.

## Risks
- `hantro_hevc_dec_init()` does not free `tile_sizes` if scaling-list allocation fails before returning `-ENOMEM`; callers must handle cleanup or this should be audited.
- Tile buffer reallocation frees existing buffers before allocating replacements; allocation failure leaves some buffers NULL and decoding cannot proceed.
- Reference-slot management is simple and bounded; too many simultaneously used POCs returns `-EINVAL` through the G2 setup path.
- Compression enablement depends on `hantro_needs_postproc(ctx, ctx->vpu_dst_fmt)`, so format/postprocessor decisions affect buffer layout.

## Test/Build Signals
- Build requires `CONFIG_VIDEO_HANTRO_HEVC_RFC` gating and HEVC stateless controls.
- Runtime tests should exercise tiled streams with increasing tile columns, NV12_4L4 alignment validation, reference buffer churn, compression enabled/disabled, and cleanup after failed allocation paths.

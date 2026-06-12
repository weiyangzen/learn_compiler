# Research: sources/linux/drivers/media/platform/verisilicon/hantro_g2_hevc_dec.c

## Purpose
`hantro_g2_hevc_dec.c` programs the G2 decoder for one stateless HEVC frame decode. It translates prepared HEVC SPS/PPS/decode/scaling controls into G2 register fields, tile buffers, reference lists, POC state, stream buffers, scaling-list memory, and compressed-reference addresses.

## Important APIs/Data Structures
- `hantro_g2_hevc_dec_run(struct hantro_ctx *ctx)` is the exported G2 HEVC run function.
- `prepare_tile_info_buffer()` writes tile width/height pairs into `ctx->hevc_dec.tile_sizes` and programs tile count/enable registers.
- `compute_header_skip_length()` calculates the bit count after slice type that hardware must skip based on PPS/SPS/decode params.
- `set_params()` writes bit depth, geometry, CTB/block/transform sizes, prediction/filter/PCM/deblocking/QP/tile/list flags, and APF settings.
- `set_ref_pic_list()` and `set_ref()` build reference-list register indices, write POC deltas, map HEVC DPB entries to internal reference buffers, and program luma/chroma/MV/compressed reference addresses.
- `set_buffers()` writes source stream and auxiliary tile buffers. `prepare_scaling_list_buffer()` packs scaling lists in hardware order.

## Control Flow
The run function first calls `hantro_hevc_dec_prepare_run()` to apply request controls, validate SPS/format compatibility, and allocate tile buffers if the PPS requires more tile columns. It then writes parameter registers, programs references and output addresses, sets source/tile/scaling buffers, completes request handling, selects `HEVC_DEC_MODE`, enables clock gating/output/compression behavior, configures bus/swap settings, and starts decode by writing `G2_REG_INTERRUPT_DEC_E`.

## Dependencies
It depends on `hantro_hw.h`, `hantro_g2_regs.h`, V4L2 HEVC stateless controls, and common HEVC state management from `hantro_hevc.c`. It also uses G2 layout helpers from `hantro_g2.c`.

## Integration Points
- `hantro_hevc_dec_prepare_run()` supplies `ctx->hevc_dec.ctrls` and tile/scaling buffers.
- `hantro_hevc_ref_init()`, `hantro_hevc_get_ref_buf()`, and `hantro_hevc_add_ref_buf()` manage internal reference slots.
- `hantro_get_dec_buf_addr()` integrates with postprocessor intermediate buffers.
- G2 IRQ/reset code completes or recovers jobs.

## Risks
- Tile buffer contents and dimensions are derived from PPS arrays and CTB geometry; malformed or unsupported tile controls can misprogram hardware.
- `get_dpb_index()` returns zero when `index > num_active_dpb_entries`; boundary behavior around equal values should be handled cautiously when changing reference-list logic.
- The POC register fill uses signed byte differences for active refs and then fills remaining entries with the current POC value; hardware expectations are subtle.
- Compression addresses are programmed even though compression can be bypassed; offsets must remain consistent with postprocessor allocation sizes.

## Test/Build Signals
- Build requires HEVC stateless control definitions and G2 register descriptors.
- Runtime tests should include 8-bit and 10-bit streams, tiled and non-tiled PPS, scaling-list enabled/disabled, long-term references, IRAP/non-IRAP frames, compressed-reference enabled builds, and postprocessed output formats.

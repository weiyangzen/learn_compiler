# Research: sources/linux/drivers/media/platform/verisilicon/hantro_g2_vp9_dec.c

## Purpose
`hantro_g2_vp9_dec.c` programs the G2 decoder for stateless VP9 frame decoding and maintains the VP9 state that must persist across frames. It handles VP9 probability contexts, segmentation state, tile geometry, references, motion-vector buffers, hardware counter feedback, and legacy versus newer G2 register layouts.

## Important APIs/Data Structures
- `hantro_g2_vp9_dec_run(struct hantro_ctx *ctx)` is the exported VP9 run function.
- `hantro_g2_vp9_dec_done(struct hantro_ctx *ctx)` adapts VP9 probabilities from hardware counters and stores the refreshed frame context.
- `enum hantro_ref_frames` maps VP9 reference names to hardware values.
- `struct hantro_vp9_ref_reg` groups width/height/scale/address registers for last/golden/alt references.
- `start_prepare_run()` applies V4L2 request controls, fetches frame and compressed-header controls, resets/loads frame contexts, and applies forward probability updates.
- Configuration helpers cover output layout, references, tile info, segmentation, loop filter, dimensions, bit depth, quantization, interpolation/reference mode, compound references, probability table packing, counter buffer address, segment map ping-pong, and stream offsets.

## Control Flow
`hantro_g2_vp9_dec_run()` calls `start_prepare_run()`, fetches source/destination buffers, and delegates to `config_registers()`. `config_registers()` updates current decoded-buffer metadata, chooses a motion-vector reference, detects intra-only and resolution changes, writes common G2 mode/bus/swap/clock fields, then programs output, references, tile buffers, segmentation, filters, dimensions, bit depth, quantization, probabilities, counters, segment maps, and source stream location. It completes request setup and starts decode with `G2_REG_INTERRUPT_DEC_E`. On successful IRQ completion, the common driver invokes `.done`, where `hantro_g2_vp9_dec_done()` conditionally refreshes VP9 frame contexts using hardware counters and then records `last = cur`.

## Dependencies
It depends on V4L2 VP9 helper APIs (`v4l2_vp9_reset_frame_ctx`, `v4l2_vp9_fw_update_probs`, probability adaptation helpers and tables), videobuf2 DMA-contig, local `hantro_vp9.h` probability/counter layouts, `hantro.h`, and `hantro_g2_regs.h`. It uses G2 layout helpers from `hantro_g2.c`.

## Integration Points
- `ctx->vp9_dec` fields declared in `hantro_hw.h` store probability tables, frame contexts, tile layout caches, segment maps, counters, and current/last frame metadata.
- `struct hantro_decoded_buffer` stores VP9 width/height/bit-depth/chroma/MV offsets for future references.
- G2 IRQ completion triggers `.done` only for `VB2_BUF_STATE_DONE` through `hantro_irq_done()`.
- Postprocessor-aware `hantro_get_dec_buf_addr()` determines output/reference base addresses.

## Risks
- Probability and counter packing is highly layout-sensitive and tied to `hantro_vp9.h`; structure layout changes can break hardware decoding without compiler errors.
- Segment-map ping-pong depends on `active_segment` and update flags; error-resilient/intra frames reset maps and feature data.
- Legacy-register conditionals program different swap and tile-count fields; new variants must set `legacy_regs` accurately.
- Source stream setup differs between legacy and non-legacy cores, especially around aligned base addresses and `g2_strm_start_offset`.
- `hantro_g2_vp9_dec_done()` uses stack-backed temporary arrays assigned into `counts` only for the duration of adaptation calls; extending their lifetime would be unsafe.

## Test/Build Signals
- Build requires `hantro_vp9.h` layouts and V4L2 VP9 stateless helpers.
- Runtime tests should cover keyframes, intra-only frames, interframes with all refs, resolution changes, error resilient mode, frame context refresh/parallel mode combinations, segmentation updates, tile rows/columns, 8-bit profile 0 streams, and both legacy and non-legacy G2 variants.

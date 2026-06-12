# Research: sources/linux/drivers/media/platform/verisilicon/hantro_g2.c

## Purpose
`hantro_g2.c` contains common control helpers for the G2 decoder block: active-state detection, abort-based reset, IRQ handling, and decoded-buffer layout offset calculations used by G2 HEVC and VP9.

## Important APIs/Data Structures
- `hantro_g2_reset(struct hantro_ctx *ctx)` checks if decode is active and, if needed, requests hardware abort while disabling IRQs, then polls until the decoder stops.
- `hantro_g2_irq(int irq, void *dev_id)` handles G2 decoder IRQ status, clears interrupt bits, gates clocks, reports success on ready, logs specific warning causes, and completes errors when hardware is no longer running.
- `hantro_g2_chroma_offset()`, `hantro_g2_motion_vectors_offset()`, `hantro_g2_luma_compress_offset()`, and `hantro_g2_chroma_compress_offset()` compute layout offsets inside decoded/reference buffers.
- Internal `hantro_g2_mv_size()` derives HEVC motion-vector size from SPS CTB dimensions.

## Control Flow
On IRQ, the handler ignores non-G2 IRQs, clears IRQ/status fields with generic G2 register descriptors, gates the decoder clock, and completes immediately on `DEC_RDY_INT`. Abort interrupts are logged without completing because abort handling disables interrupts. Error/bus/timeout/last-slice statuses are logged; if hardware still has `DEC_E` set, the handler leaves completion to a later IRQ or watchdog, otherwise it completes the job with error. Reset uses the abort bit and a millisecond polling loop to avoid programming an active IP.

## Dependencies
This file depends on Linux delay helpers, `hantro_hw.h`, and `hantro_g2_regs.h`. HEVC offset helpers depend on `ctx->hevc_dec.ctrls.sps` being populated before use.

## Integration Points
- G2 HEVC and VP9 run files use the layout offset helpers to place luma/chroma/MV/compression data.
- G2 codec ops use `hantro_g2_reset` as a reset callback.
- Variant IRQ tables reference `hantro_g2_irq`.
- Completion flows into `hantro_irq_done()` in `hantro_drv.c`.

## Risks
- Abort reset can spin indefinitely if `hantro_g2_active()` never clears; the comment notes hard reset would be preferable.
- Error IRQs that leave `DEC_E` set intentionally do not finish the job, so watchdog behavior is part of the error path.
- Offset helpers assume buffer layout and `ctx->ref_fmt` are already synchronized with codec bit depth/output format.

## Test/Build Signals
- Build requires G2 register descriptors and HEVC structs.
- Runtime signals include ready IRQ completion, warning logs for bus/decode/timeout conditions, no CPU hang on reset, and correct output/reference layout for HEVC and VP9 decode streams.

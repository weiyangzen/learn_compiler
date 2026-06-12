# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-vp9.c

## Purpose

This file implements VP9 stateless decode for legacy RKVDEC hardware. It translates V4L2 VP9 frame and compressed-header controls into probability tables, segmentation maps, count buffers, reference scaling state, motion-vector base addresses, and legacy RKVDEC registers.

## Important APIs/Data Structures

- `struct rkvdec_vp9_priv_tbl` contains hardware probability data and two segmentation maps.
- `struct rkvdec_vp9_ctx` owns private/count DMA tables, V4L2 frame contexts, current/last frame metadata, and `struct rkvdec_regs`.
- `struct rkvdec_vp9_frame_info` tracks VP9 state needed across frames.
- `rkvdec_vp9_fmt_ops` exports `adjust_fmt`, `start`, `stop`, `run`, and `done`.
- Count structures map hardware symbol-count memory into `struct v4l2_vp9_frame_symbol_counts` pointers for probability adaptation.

## Control Flow

`start()` allocates the probability/segmap table and count table, then initializes V4L2 count pointers. `run()` applies request controls, validates profile and resolution, updates frame probabilities from compressed-header controls, initializes hardware probabilities, configures registers and segmentation maps, schedules a fixed watchdog, enables prefetch caches, applies QoS quirks, and starts decode through `RKVDEC_REG_INTERRUPT`. `done()` refreshes VP9 frame contexts from hardware counts when appropriate and updates last-frame metadata.

## Dependencies

The backend depends on V4L2 VP9 helpers, vb2 DMA-contig buffers, legacy `rkvdec-regs.h`, V4L2 mem2mem request control flow, and core watchdog/QoS helpers.

## Integration Points

The core format table exposes VP9 as `V4L2_PIX_FMT_VP9_FRAME` for legacy variants. Capture buffers are wrapped as `struct rkvdec_decoded_buffer` so VP9 reference width, height, and bit depth metadata can follow buffers between frames.

## Risks

VP9 state spans frames, so errors in `done()` can poison future probability contexts. Resolution validation requires userspace to update capture format before a bitstream size change. Motion-vector base-address calculation depends on aligned pitch/height and bit depth matching capture allocation. The fixed 2-second watchdog differs from VDPU38x timeout-derived scheduling.

## Test/Build Signals

Build signals include compilation against current V4L2 VP9 helper APIs. Runtime signals include VP9 profile 0 decode, correct rejection of profile or resolution mismatches, stable reference-frame playback, no probability adaptation crashes, and no watchdog timeouts on valid streams.

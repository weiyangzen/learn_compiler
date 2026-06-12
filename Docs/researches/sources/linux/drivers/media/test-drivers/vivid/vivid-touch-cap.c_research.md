# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-touch-cap.c

## Purpose
`vivid-touch-cap.c` implements V4L2 touch capture support. It defines touch queue operations, format/input/stream-parameter ioctls, touch format initialization, and synthetic touch frame generation.

## Important APIs/Data Structures
Exports include `vivid_touch_cap_qops`, `vivid_enum_fmt_tch()`, `vivid_g_fmt_tch()`, `vivid_g_fmt_tch_mplane()`, input getters/setters, `vivid_set_touch()`, `vivid_g_parm_tch()`, and `vivid_fillbuff_tch()`. Important constants and enum values come from `vivid-touch-cap.h`.

## Control Flow
Queue setup/prepare validates one plane with `dev->tch_format.sizeimage`; queued buffers enter `touch_cap_active`. Streaming starts/stops the touch kthread. Format ioctls expose `V4L2_TCH_FMT_DELTA_TD16` in single- or multi-planar form. `vivid_fillbuff_tch()` emits a sequence of patterns: taps, movement, zoom in/out, palm press, and multiple pressure points, with low-level noise added first.

## Dependencies
It depends on vivid core, touch kthread API, video common conversion helper `fmt_sp2mp()`, random number APIs, vb2, and V4L2 touch/pixel format types.

## Integration Points
The touch kthread calls `vivid_fillbuff_tch()`. Device setup uses `vivid_set_touch()` to initialize dimensions and size. Control/request completion is handled through the queue and kthread paths.

## Risks
Endian conversion only runs after non-noise pattern generation; early return for idle frames skips conversion on big-endian builds, so noise-only buffers may remain CPU-endian. Pattern indexing assumes fixed 21x12 dimensions and 16-frame cycles. Pressure generation uses random values, making exact buffer contents non-deterministic.

## Test/Build Signals
Runtime signals include correct touch format size, mplane/splane behavior, one input named “Vivid Touch”, frame sequence pattern progression, and streaming start/stop error cleanup.

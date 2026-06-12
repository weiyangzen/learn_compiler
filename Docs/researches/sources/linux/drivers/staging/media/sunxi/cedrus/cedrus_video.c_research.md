# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_video.c

## Purpose
This file implements Cedrus V4L2 ioctl format negotiation, vb2 queue operations, codec selection, buffer validation, runtime-PM stream transitions, and request-capable mem2mem queue initialization.

## Important APIs/Data Structures
`cedrus_formats` lists supported source compressed formats and capture raw formats with direction and capability masks. Exported APIs are `cedrus_ioctl_ops`, `cedrus_queue_init()`, `cedrus_prepare_format()`, `cedrus_reset_cap_format()`, and `cedrus_reset_out_format()`.

## Control Flow
Format enumeration filters by direction and SoC capability. TRY/S_FMT clamps sizes and prepares `sizeimage`/stride. OUTPUT S_FMT selects the active codec ops and propagates colorimetry to CAPTURE. Queue setup validates single-plane sizes. OUTPUT streaming resumes runtime PM and calls codec `start`; stop calls codec `stop` and releases PM. Buffers queue into the mem2mem context and request completion is delegated to V4L2 controls.

## Dependencies
It depends on vb2 dma-contig memory, V4L2 ioctl/event/mem2mem helpers, runtime PM, and codec ops declared in `cedrus.h`.

## Integration Points
`cedrus.c` installs `cedrus_ioctl_ops` on the video device and passes `cedrus_queue_init()` to `v4l2_m2m_ctx_init()`. `cedrus_dec.c` later consumes the selected `ctx->current_codec`.

## Risks
Output format changes reset capture format and are blocked when peer queues are busy. H.264/HEVC set `VB2_V4L2_FL_SUPPORTS_M2M_HOLD_CAPTURE_BUF`, affecting multi-slice behavior. Size calculations must stay consistent with DMA address helpers and codec extra capture storage.

## Test/Build Signals
Runtime signals include correct format enumeration per capability, EBUSY on illegal format changes, successful request-only OUTPUT queueing, PM get/put pairing, and buffers completing through mem2mem.

# Research: sources/linux/drivers/staging/media/meson/vdec/vdec_helpers.c

## Purpose
This file provides shared utility functions for the Meson VDEC driver: relaxed DOS/parser register access, AM21C compressed-frame size calculations, Meson canvas setup for capture buffers, timestamp bookkeeping, destination-buffer completion, pixel-aspect calculation, source-change event emission, and session abort.

## Important APIs/Data Structures
- Exported register helpers: `amvdec_read_dos()`, `amvdec_write_dos()`, `amvdec_write_dos_bits()`, `amvdec_clear_dos_bits()`, `amvdec_read_parser()`, and `amvdec_write_parser()`.
- AM21C helpers calculate body, header, and total compressed buffer sizes.
- `amvdec_set_canvases()` maps queued capture VB2 buffers into Meson canvas IDs for NV12M or YUV420M output and records firmware-index to VB2-index mapping.
- Timestamp helpers add/remove source timestamps keyed by VIFIFO offsets.
- Destination completion helpers complete buffers by direct pointer, by VIFIFO offset, or by firmware buffer index.
- `amvdec_set_par_from_dar()`, `amvdec_src_change()`, and `amvdec_abort()` provide common V4L2-facing behavior.

## Control Flow
Canvas setup iterates all queued destination buffers, allocates canvas IDs per plane, configures canvas geometry/endianness, writes packed canvas IDs to hardware registers, and records firmware index mapping. ESParser adds timestamp records before feeding source data. Codec IRQs call completion helpers; those match timestamps either FIFO-order or by offset, set plane payloads, sequence, flags, field, timecode, and EOS/LAST behavior, complete the VB2 buffer, decrement parser queued count when matched, and reschedule parser work. Source-change updates the minimum capture buffer control, either resumes immediately if the current capture queue is already sufficient or updates dimensions/status and queues a V4L2 source-change event.

## Dependencies
The file depends on Linux `gcd()`, V4L2 mem2mem/event helpers, VB2 DMA-contig, Meson canvas APIs, and shared `amvdec_session` state from `vdec.h` through `vdec_helpers.h`.

## Integration Points
All codec and engine files use register helpers. MPEG/H.264 use canvas setup and buffer completion by index. VP9 and ESParser depend on timestamp and completion behavior. `vdec.c` calls cleanup and reacts to source-change status/events established here.

## Risks
Register helpers are relaxed MMIO without barriers, so ordering relies on hardware expectations and caller sequencing. Canvas allocation accumulates in the session and must be freed on streamoff. Timestamp matching by offset can complete buffers with zero timestamp if no match is found, while the `allow_drop` parameter is present in the signature but not used in the visible implementation. `amvdec_dst_buf_done_idx()` trusts `fw_idx_to_vb2_idx[buf_idx]` bounds. Source-change immediate resume calls codec resume while capture is already streaming, so codec resume must be robust.

## Test/Build Signals
Runtime signals include valid canvas IDs, correct decoded buffer payload sizes, matching timestamps/timecodes/flags on capture buffers, EOS and LAST events, source-change events with updated minimum buffers, and queue-error behavior when `amvdec_abort()` is invoked.

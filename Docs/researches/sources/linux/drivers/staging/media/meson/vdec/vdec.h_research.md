# Research: sources/linux/drivers/staging/media/meson/vdec/vdec.h

## Purpose
This header defines the shared core/session/format/ops data model for the Meson VDEC driver. It is the contract between the V4L2 core file, codec implementations, VDEC engine implementations, ESParser, helpers, and platform format tables.

## Important APIs/Data Structures
- `MAX_CANVAS` defines canvas allocation capacity for up to 32 three-plane buffers.
- `struct amvdec_buffer` tracks buffers pending firmware recycling.
- `struct amvdec_timestamp` associates source timestamps/timecode/flags with VIFIFO offsets for later capture-buffer completion.
- `struct amvdec_core` stores MMIO bases, AO regmap, devices, platform data, canvas provider, clocks, reset, video/v4l2 devices, current session, and global lock.
- `struct amvdec_ops` defines engine callbacks: start, stop, parser configuration, and VIFIFO level.
- `struct amvdec_codec_ops` defines codec callbacks for lifecycle, firmware extension, pending buffers, recycle, drain/resume, EOS sequence, and IRQ handling.
- `struct amvdec_format` binds coded pixel format, limits, flags, engine ops, codec ops, firmware path, and capture formats.
- `struct amvdec_session` stores all per-filehandle V4L2/mem2mem queues, selected formats, dimensions/colorspace/PAR, parser work, stream flags, counters, VIFIFO allocation, recycle/timestamp lists, buffer-index mapping, status, and codec private data.

## Control Flow
The header has no implementation flow, but its ops tables define the runtime dispatch path. `vdec.c` selects an `amvdec_format`, then calls engine and codec ops through the session. ESParser and helpers mutate shared session counters/lists and completion state.

## Dependencies
It includes IRQ return, regmap, list, VB2 V4L2, V4L2 controls/device, Meson canvas, and `vdec_platform.h` for platform revisions/formats. All codec and engine files depend on these shared types.

## Integration Points
This is the primary ABI within the driver. Codec files define `amvdec_codec_ops`; engine files define `amvdec_ops`; platform data references both; `vdec.c` owns sessions/core; helper and parser files use the shared fields directly.

## Risks
The structures expose many mutable fields across files, so invariants such as single current session, `fw_idx_to_vb2_idx` validity, timestamp list ordering, and capture buffer counts are distributed. Changing field semantics can silently break codec or parser assumptions. The ops interfaces allow optional callbacks, so callers must continue guarding absent functions.

## Test/Build Signals
Build signals include all Meson VDEC objects compiling against this header. Runtime signals include correct cross-file behavior: format-selected callbacks, parser feeding, timestamp matching, recycling, source changes, and per-codec IRQ handling.

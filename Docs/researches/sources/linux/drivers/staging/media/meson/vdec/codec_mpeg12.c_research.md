# Research: sources/linux/drivers/staging/media/meson/vdec/codec_mpeg12.c

## Purpose
This file implements MPEG-1/2 codec operations for the Meson VDEC_1 engine. It allocates a small firmware workspace, programs canvas/output registers, handles decoded-frame mailbox notifications, computes pixel aspect ratio from MPEG display aspect ratio, and provides an EOS sequence.

## Important APIs/Data Structures
- `struct codec_mpeg12` stores the MPEG workspace DMA allocation.
- Scratch-register aliases map firmware mailbox registers to sequence info, picture info, buffer in/out, command, MV workspace, error count, frame offset, wait buffer, and fatal error.
- `codec_mpeg12_ops` exports start/stop, ISR/threaded ISR, recycling callbacks, and EOS sequence.
- `eos_sequence` is the MPEG sequence-end code padded to one KiB.

## Control Flow
Start allocates codec private state and workspace, maps capture buffers to canvases, powers VLD, writes the MV workspace address, clears/scaffolds MPEG and parser registers, sets initial command dimensions, and marks a keyframe as found. Recycling waits for `MREG_BUFFERIN` to be free, then writes `buf_idx + 1`. The threaded ISR clears the mailbox, aborts on fatal error, checks `MREG_BUFFEROUT`, skips an unclear all-ones status pattern, reads progressive/interlaced field information, updates DAR-derived PAR, reads frame offset, completes the destination buffer by firmware index, then clears `MREG_BUFFEROUT`. Stop frees workspace memory.

## Dependencies
The file depends on V4L2 mem2mem/VB2 DMA headers, register helpers and timestamp completion helpers from `vdec_helpers.h`, DOS register definitions, and shared `amvdec_session`/codec ops from `vdec.h` through `codec_mpeg12.h`.

## Integration Points
Platform format tables use `codec_mpeg12_ops` for MPEG-1/2 formats on the VDEC_1 engine. VDEC_1 firmware lifecycle calls start/stop, VDEC IRQ dispatch calls the ISR pair, and the generic mem2mem session receives completed destination buffers and pixel-aspect updates.

## Risks
The firmware protocol uses magic scratch registers and an unclear ignored bufferout pattern. Buffer indexes are limited to eight via `& 7`, so canvas setup and firmware expectations must align. DAR parsing supports only the standard 4:3, 16:9, and 2.21:1 codes; other values fall back to square pixels. Workspace allocation failure and canvas allocation failure are handled, but all subsequent register writes assume hardware readiness.

## Test/Build Signals
Build signal is a linked `codec_mpeg12_ops` in `meson-vdec`. Runtime tests should decode MPEG-1 and MPEG-2 streams, verify source/capture dimensions from userspace configuration, confirm interlaced field flags, validate PAR for 4:3/16:9 streams, exercise EOS, and check that fatal firmware errors abort queues.

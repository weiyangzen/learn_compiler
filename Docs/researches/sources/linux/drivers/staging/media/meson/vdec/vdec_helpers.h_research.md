# Research: sources/linux/drivers/staging/media/meson/vdec/vdec_helpers.h

## Purpose
This header declares shared helper APIs for Meson VDEC codecs, engines, ESParser, and core code.

## Important APIs/Data Structures
- Canvas mapping API: `amvdec_set_canvases()`.
- DOS/parser MMIO helpers for read/write/set/clear operations.
- AM21C size helpers for compressed output buffers.
- Destination completion helpers: by index, by buffer pointer, and by offset.
- Timestamp list helpers: `amvdec_add_ts()` and `amvdec_remove_ts()`.
- Pixel-aspect/source-change/session-abort helpers: `amvdec_set_par_from_dar()`, `amvdec_src_change()`, and `amvdec_abort()`.

## Control Flow
The header only declares functions. Runtime flow is implemented in `vdec_helpers.c`, and callers use these helpers inside stream setup, parser feeding, codec IRQs, and error paths.

## Dependencies
It includes `vdec.h` for core/session types and V4L2/VB2 structures. Implementations depend on V4L2 mem2mem, event, DMA-contig, and Meson canvas APIs.

## Integration Points
Codec files call register, canvas, buffer completion, PAR, source-change, and abort helpers. ESParser calls timestamp helpers. VDEC engine files use register helpers. The core relies on source-change and completion behavior to satisfy V4L2 userspace contracts.

## Risks
Because these helpers are cross-cutting, changes can affect every codec. Buffer-index, timestamp, and canvas invariants must match codec firmware protocols. Optional behavior such as offset matching and EOS flagging is centralized here, so bugs surface as generic decode/timestamp issues rather than codec-local failures.

## Test/Build Signals
Successful compile/link of all Meson VDEC objects verifies declarations. Runtime decode tests should confirm register access, canvas setup, timestamp propagation, destination buffer completion, source-change events, and abort handling.

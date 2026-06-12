# Research: sources/linux/drivers/media/pci/ivtv/ivtv-vbi.h

## Purpose
Declares the VBI processing and output update API shared by ivtv file I/O, IRQ, and stream paths.

## Important APIs/Data Structures
Exports `ivtv_write_vbi_from_user`, `ivtv_process_vbi_data`, `ivtv_disable_cc`, and `ivtv_vbi_work_handler`. It also declares `ivtv_used_line` and `ivtv_set_vbi`, though their implementations are outside this listed file set.

## Control Flow
No executable flow is present. The prototypes separate user-supplied sliced VBI writes, DMA buffer VBI processing, closed-caption disable, and deferred work handling.

## Dependencies
Requires `struct ivtv`, `struct ivtv_buffer`, V4L2 sliced VBI types, user pointer annotations, and stream type values through driver headers.

## Integration Points
Included by IRQ code for DMA-completed VBI buffers, fileops for sliced VBI writes, and stream/control paths that update VBI settings.

## Risks
Some declarations refer to functions not implemented in `ivtv-vbi.c`, so link coverage depends on the wider ivtv build. Callers must pass the correct stream type to `ivtv_process_vbi_data`.

## Test/Build Signals
Build signals include successful linkage of all declared functions. Runtime VBI tests should cover both user writes and interrupt-driven buffer processing.

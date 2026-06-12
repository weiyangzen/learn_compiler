# Research: sources/linux/drivers/gpu/drm/vboxvideo/vbva_base.c

## Purpose
Implements the VirtualBox VBVA ring-buffer protocol used to stream graphics update records from guest VRAM to the host.

## Important APIs/Data Structures
- `vbva_enable()` and `vbva_disable()` tell the host whether a screen's command buffer is active.
- `vbva_buffer_begin_update()`, `vbva_write()`, and `vbva_buffer_end_update()` create and fill partial records in the ring.
- `vbva_setup_buffer_context()` stores the VRAM offset and length for a per-screen buffer.

## Control Flow
- Enable zeroes the VRAM buffer, sets thresholds and data length, stores the mapped pointer, and sends a `VBVA_ENABLE` command.
- Begin update checks host mode-enabled state, reserves a record slot, flushing if full, and marks it partial.
- Write copies data into the circular data area, flushing and chunking to preserve the partial-write threshold, then advances free offset and record length.
- End update clears the partial flag and resets context overflow/current-record state.

## Dependencies
- Depends on VBVA ring structs/flags, HGSMI command allocation, and host-updated `vbva_buffer` fields.

## Integration Points
- Used by `vbox_main.c` to enable buffers and by `vbox_mode.c` to submit dirty rectangle commands.

## Risks
- Ring offsets are shared with the host; overflow or stale host flags can drop updates.
- Pointer arithmetic on `const void *p` relies on compiler extensions common in kernel C.

## Test/Build Signals
- Runtime signals include successful dirty rectangle delivery and absence of repeated `buffer_overflow` failures.

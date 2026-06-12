# Research: sources/linux/drivers/gpu/drm/sti/sti_cursor.c

## Purpose
`sti_cursor.c` implements the STi hardware cursor as a DRM universal cursor plane. It accepts ARGB8888 cursor buffers, converts them to the cursor engine's CLUT8 format, manages DMA memory for CLUT/pixmap data, and programs cursor position/size registers during atomic updates.

## Important APIs/Data Structures
The main object is `struct sti_cursor`, embedding `struct sti_plane`, device/register pointers, dimensions, DMA CLUT, and DMA pixmap. `struct dma_pixmap` tracks converted cursor memory. Public API is `sti_cursor_create()`. Plane helper hooks are `sti_cursor_atomic_check()`, `sti_cursor_atomic_update()`, and `sti_cursor_atomic_disable()`.

## Control Flow
Create allocates the cursor, allocates a 256-entry CLUT, initializes ARGB444 CLUT values, registers a universal cursor plane, adds helper funcs, and attaches plane properties. Atomic check validates CRTC/fb, clamps destination to mode bounds, enforces 1..128 source size, reallocates the pixmap on size changes, and verifies a DMA GEM object exists. Atomic update converts the framebuffer from ARGB8888 to CLUT8, programs active-window start/end, pixmap address, pitch/size, position, CLUT address, and CLUT update bit, then marks the plane updated. Disable marks the plane disabling for CRTC flush.

## Dependencies
The file uses DMA coherent/write-combine allocation, DRM atomic/FB/GEM DMA helpers, compositor/plane/VTG helpers, and MMIO register writes.

## Integration Points
`sti_compositor.c` creates the cursor plane and passes it to CRTC creation. `sti_crtc_atomic_flush()` observes cursor status, enables/disables the mixer cursor layer, and marks cursor disabled immediately when disabling.

## Risks
Pixmap allocation occurs in atomic check and may fail. The conversion reduces ARGB8888 to 2 bits per channel, so visual precision is intentionally lossy. The code assumes the GEM DMA object has a CPU mapping (`vaddr`) suitable for conversion.

## Test/Build Signals
Build signals require DRM universal plane and GEM DMA helper APIs. Runtime signals include cursor sizes at min/max boundaries, cursor movement without framebuffer change, debugfs `cursor` register dumps, and clean disable through mixer status transitions.

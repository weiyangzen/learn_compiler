# Research: sources/linux/drivers/staging/sm750fb/sm750_cursor.h

## Purpose
`sm750_cursor.h` declares the SM750 hardware cursor helper interface. It lets the main framebuffer driver update cursor enable state, dimensions, position, colors, and image data without exposing the cursor register details.

## Important APIs/Data Structures
The file declares `sm750_hw_cursor_enable()`, `sm750_hw_cursor_disable()`, `sm750_hw_cursor_set_size()`, `sm750_hw_cursor_set_pos()`, `sm750_hw_cursor_set_color()`, `sm750_hw_cursor_set_data()`, and `sm750_hw_cursor_set_data2()`. All functions operate on `struct lynx_cursor`, defined in `sm750.h`.

## Control Flow
There is no control flow in this header. The intended sequence is driven by fbdev cursor updates: disable current cursor, apply requested size/position/color/image changes, then re-enable when requested.

## Dependencies
The header depends on `struct lynx_cursor` and types `u8`, `u16`, and `u32` being visible through including files. It is paired with the implementation in `sm750_cursor.c`.

## Integration Points
`sm750.c` includes this header for direct calls from `lynxfb_ops_cursor()` and for cursor disable during framebuffer setup. The implementation writes to cursor MMIO and cursor image memory initialized by `lynxfb_set_fbinfo()`.

## Risks
The header does not document constraints such as maximum 64x64 dimensions, 1 bpp source depth, or cursor memory layout; callers must learn these from `sm750.c` and `sm750_cursor.c`. `sm750_hw_cursor_set_data2()` is declared but not used by the listed main driver path.

## Test/Build Signals
Compilation catches mismatches with `sm750_cursor.c` and `sm750.c`. Runtime testing should exercise fbdev cursor updates with shape, image, color map, position, and enable/disable changes.

# Research: sources/linux/drivers/staging/sm750fb/sm750_cursor.c

## Purpose
`sm750_cursor.c` implements hardware cursor register programming and cursor-image formatting for SM750-family chips. It is called from fbdev cursor operations in the main driver.

## Important APIs/Data Structures
The exported functions are `sm750_hw_cursor_enable()`, `sm750_hw_cursor_disable()`, `sm750_hw_cursor_set_size()`, `sm750_hw_cursor_set_pos()`, `sm750_hw_cursor_set_color()`, `sm750_hw_cursor_set_data()`, and `sm750_hw_cursor_set_data2()`. They operate on `struct lynx_cursor`, which contains cursor dimensions, maximum size, framebuffer cursor storage, offset, and cursor MMIO base.

## Control Flow
Enable writes the cursor framebuffer offset plus enable bit to `HWC_ADDRESS`; disable clears that register. Position writes x/y fields to `HWC_LOCATION`. Color converts foreground/background RGB565 values into cursor color registers. The data conversion functions walk the 1 bpp cursor color and mask buffers, pack each group of 8 pixels into 16-bit two-bit cursor entries, and write them to the cursor image buffer with row padding based on maximum cursor width.

## Dependencies
The file depends on Linux I/O accessors and framebuffer cursor ROP constants, plus `sm750.h` and `sm750_cursor.h`. The main driver initializes the cursor MMIO address and framebuffer-backed cursor image storage before calling these functions.

## Integration Points
`sm750.c` calls these helpers from `lynxfb_ops_cursor()` after validating size/depth. `lynxfb_set_fbinfo()` assigns cursor memory at the end of each CRTC's framebuffer region and computes the per-channel cursor MMIO address.

## Risks
Cursor data conversion assumes 1 bpp input and power-of-two-like pitch behavior. `sm750_hw_cursor_set_data2()` advances rows when `!(i & (pitch - 1))`, which triggers on the first byte of a row rather than after a full row and differs from `sm750_hw_cursor_set_data()`. MMIO and framebuffer writes depend on correct cursor offsets to avoid overwriting visible framebuffer data.

## Test/Build Signals
Build signals are prototype consistency with `sm750_cursor.h`. Runtime validation includes enabling/disabling the cursor, moving it with framebuffer panning offsets, changing cursor colors, and rendering cursor masks correctly for copy and XOR ROPs.

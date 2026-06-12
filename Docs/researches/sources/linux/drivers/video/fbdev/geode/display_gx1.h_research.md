# Research: sources/linux/drivers/video/fbdev/geode/display_gx1.h

## Purpose
`display_gx1.h` declares the GX1 display-controller interface and defines configuration, memory-controller, and display-controller register offsets and bitfields used by `display_gx1.c` and the GX1 framebuffer core.

## Important APIs/Data Structures
The header declares `gx1_gx_base()`, `gx1_frame_buffer_size()`, and `extern const struct geode_dc_ops gx1_dc_ops`.

Register definitions cover configuration I/O registers (`CONFIG_CCR3`, `CONFIG_GCR`), memory-controller registers (`MC_BANK_CFG`, `MC_GBASE_ADD` and masks), palette registers, unlock code, general config, timing config, output config, framebuffer offsets, line delta, buffer size, horizontal/vertical timing registers, cursor/icon registers, and FIFO diagnostics.

## Control Flow
This header contains no executable flow. It provides constants that allow the C implementation to sequence register unlock, timing disable, mode programming, output enable, and palette writes.

## Dependencies
The declaration of `gx1_dc_ops` depends on `struct geode_dc_ops`, supplied by `geodefb.h` in users that include both headers. Register macros assume GX1 hardware layout.

## Integration Points
`display_gx1.c` includes this header for register programming. The GX1 core can include it to call size/base helpers and attach `gx1_dc_ops` to its private state.

## Risks
Duplicate definitions for `DC_PAL_ADDRESS` and `DC_PAL_DATA` appear in the header, which is harmless if identical but easy to desynchronize during edits. Register bit definitions are raw hardware contracts; mistakes can blank displays or corrupt timing. Some bits have overlapping aliases, so users must understand context.

## Test/Build Signals
Build validation comes from compiling `display_gx1.c` and any GX1 core users. Runtime validation is indirect through successful register programming, framebuffer-size calculation, palette writes, and stable mode output.

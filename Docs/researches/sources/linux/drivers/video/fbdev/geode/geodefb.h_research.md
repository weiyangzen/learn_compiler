# Research: sources/linux/drivers/video/fbdev/geode/geodefb.h

## Purpose
`geodefb.h` defines shared abstractions for Geode framebuffer drivers. It provides operation tables for display-controller and video-output behavior plus the common private per-framebuffer parameter structure used by GX1-style Geode code.

## Important APIs/Data Structures
`struct geode_dc_ops` contains display-controller callbacks: `set_mode()` and `set_palette_reg()`.

`struct geode_vid_ops` contains video-output callbacks: `set_dclk()`, `configure_display()`, and `blank_display()`.

`struct geodefb_par` stores CRT/panel configuration, panel dimensions, mapped display-controller and video registers, and pointers to the selected DC and video operation tables.

## Control Flow
The header has no executable control flow. It defines callback contracts used by core drivers to delegate chip-specific display timing and video-output operations.

## Dependencies
The callback signatures depend on `struct fb_info`, so includers must have fbdev declarations available. The register pointers use `void __iomem *`, tying the structures to kernel MMIO access conventions.

## Integration Points
`display_gx1.c` uses `geodefb_par` and exports a `geode_dc_ops` implementation. GX1 core code wires `dc_ops` and `vid_ops` together so fbdev mode setting can call into the appropriate display and video blocks.

## Risks
The callback pointers are not self-validating; core code must initialize them before use. `panel_x` and `panel_y` encode panel presence by nonzero dimensions, which is compact but easy to misuse if a caller forgets to initialize them.

## Test/Build Signals
Build signals come from all Geode subdrivers sharing this header. Runtime validation is indirect through successful mode setting, palette programming, display blanking, and correct CRT/panel configuration.

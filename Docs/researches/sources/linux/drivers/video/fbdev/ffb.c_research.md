# Research: sources/linux/drivers/video/fbdev/ffb.c

## Purpose
`ffb.c` implements the framebuffer driver for Sun Creator/Creator3D and Elite3D framebuffers on SPARC systems. It maps FFB/AFB drawing and DAC registers, exposes a 32 bpp truecolor fbdev device, uses selected hardware acceleration for fills, vertical scrolling, and monochrome image blits, and supports SBUS-style mmap/ioctl compatibility.

## Important APIs/Data Structures
`struct ffb_fbc` models the FFB framebuffer controller register block, including drawing, raster operation, FIFO/status, pattern, font, and configuration registers. `struct ffb_dac` models DAC type/value register pairs.

`struct ffb_par` stores the lock, mapped FBC/DAC pointers, board flags, cached foreground/background/ROP values, FIFO cache, physical base, framebuffer size, board type, and pseudo-palette.

`ffb_ops` includes SBUS default read/write/ioctl/mmap helpers, setcolreg, blank, pan, accelerated fillrect/copyarea/imageblit, and sync.

## Control Flow
Probe allocates `fb_info`, maps FBC and DAC resources from the Open Firmware platform device, initializes acceleration state and pseudo-palette, fills var data from firmware, detects AFB versus FFB and DAC cursor behavior, switches the chip from possible graphics mode into fbcon-safe state, unblanks the DAC, allocates a colormap, initializes fixed screeninfo, and registers the framebuffer.

Acceleration paths are guarded by hardware suitability. `ffb_fillrect()` programs rectangle draw operations with cached foreground and ROP. `ffb_copyarea()` only uses hardware vertical scroll when source and destination x positions match and y differs; otherwise it falls back to `cfb_copyarea()`. `ffb_imageblit()` uses the font engine only for 1 bpp images, chunking widths into 32-pixel writes; deeper images fall back to `cfb_imageblit()`.

`ffb_switch_from_graph()` waits for the engine, resets key drawing state, disables hardware cursor and overlay/window modes, and is also used by pan-display as a mode-switch cleanup hook. Blanking toggles the DAC timing-generator video-enable bit.

## Dependencies
The driver depends on SPARC UPA I/O accessors, Open Firmware platform resources, fbdev core, SBUS helper library `sbuslib.h`, and legacy fbio ioctl conventions. Generic CFB helpers handle fallback drawing.

## Integration Points
Open Firmware matching binds names `SUNW,ffb` and `SUNW,afb`. fbcon uses the registered framebuffer and acceleration flags. Userspace mmap and ioctl compatibility are provided through `sbusfb_mmap_helper()` and `sbusfb_ioctl_helper()`.

## Risks
Hardware access requires FIFO and busy polling; timeouts or unhandled status errors can stall drawing. Some operations deliberately fall back because hardware copyarea is not universally faster or correct. DAC cursor polarity differs by revision, so detection errors can leave cursor state inverted. The screen base is represented as a physical-offset pointer for SBUS conventions rather than a normal ioremapped linear framebuffer.

## Test/Build Signals
Build coverage requires SPARC fbdev and OF platform support. Runtime signals include detection logs with board type and DAC revision, successful unblank, correct 32 bpp color order, accelerated rectangle fills and 1 bpp font blits, redraw scrolling behavior, working SBUS mmap/ioctl, and clean unmap on remove.

# Research: sources/linux/drivers/video/fbdev/amifb.c

## Purpose
`amifb.c` implements the native Amiga chipset framebuffer driver for OCS, ECS, and AGA systems. It manages chip RAM allocation, Amiga display DMA, Copper lists, bitplane layout, cursor sprites, palette programming, mode validation, panning/wrapping, blanking, and software drawing operations for planar framebuffers.

## Important APIs/Data Structures
`struct amifb_par` is the main mode state and contains decoded geometry, bitplane strides, hardware register values, display-window timing, fetch timing, bitplane pointer state, and cursor state. Static chipset tables define default modes, pixel clock tags, maximum depths, fetch modes, and sprite modes. `copdisplay` stores Copper initialization and double-buffered display lists. Cursor ioctls use local `fb_fix_cursorinfo`, `fb_var_cursorinfo`, and `fb_cursorstate` structures. `amifb_ops` provides I/O memory read/write/mmap helpers plus check/set mode, colormap, blank, pan, fillrect, copyarea, imageblit, and ioctl callbacks.

## Control Flow
`module_platform_driver_probe(amifb_driver, amifb_probe)` binds to the `amiga-video` platform device. Probe parses boot options, identifies `amiga_chipset`, configures maximum depth and default mode, computes pixel clocks from `amiga_eclock`, selects a mode with `fb_find_mode()`, allocates chip RAM for video memory, sprites, and Copper lists, maps video memory write-through when possible, initializes Copper state, enables display DMA, requests the Copper interrupt, allocates a cmap, and registers the framebuffer. Mode changes flow through `amifb_check_var()` and `amifb_set_par()`: `ami_decode_var()` validates and converts fbdev geometry/timing into Amiga register fields, `ami_encode_var()` returns normalized values, and `ami_build_copper()` prepares the Copper lists. The vertical blank interrupt applies pending mode, pan, cursor, and blanking changes.

## Dependencies
The driver depends on Amiga platform globals and hardware accessors such as `amiga_chipset`, `amiga_vblank`, `amiga_eclock`, `amiga_chip_alloc()`, `custom` chip registers, `IRQ_AMIGA_COPPER`, and Zorro address translation macros. It uses fbdev core APIs, framebuffer cmap/modelist helpers, `c2p_planar()` for chunky-to-planar image blits, and architecture-specific m68k paths for sprite bit manipulation. Kconfig `FB_AMIGA` selects `FB_IOMEM_FOPS`; `FB_AMIGA_OCS`, `FB_AMIGA_ECS`, and `FB_AMIGA_AGA` compile chipset-specific branches.

## Integration Points
The fbdev core enters through `amifb_ops`, while the Amiga platform enters through the `amiga-video` platform driver. The Copper interrupt is the synchronization point for display register changes, cursor flashing, panning, and blanking. Boot options support inverse cmap, ILBM layout, monitor capabilities, fetch-start override, and mode selection. The Makefile links `c2p_planar.o` with this driver whenever `CONFIG_FB_AMIGA` is enabled.

## Risks
This driver is timing-sensitive and writes directly to display DMA and Copper state, so incorrect validation can produce unstable video. Chip RAM is shared with sprites and Copper lists; size miscalculation can corrupt adjacent structures. Many paths depend on OCS/ECS/AGA compile-time support and runtime chipset detection. The custom bit-copy/fill routines handle unaligned planar memory and overlapping copies, making boundary and width bugs high risk. Several user-copy cursor paths contain comments noting unchecked return-value concerns.

## Test/Build Signals
Build coverage should include each chipset option combination that the target supports, especially AGA paths using 8 bpp and ECS/OCS limits. Probe success logs the chipset name and video memory size after `register_framebuffer()`. Runtime signals include valid PAL/NTSC and programmable modes, correct pan/ywrap behavior, working Copper interrupt updates, palette changes while blanked and unblanked, cursor ioctls, and drawing tests for fillrect/copyarea/imageblit on planar and ILBM layouts.

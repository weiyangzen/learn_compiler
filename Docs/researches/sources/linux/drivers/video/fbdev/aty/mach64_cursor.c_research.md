# Research: sources/linux/drivers/video/fbdev/aty/mach64_cursor.c

## Purpose

`mach64_cursor.c` implements hardware cursor support for Mach64 CT/VT/GT/LT-class devices. It reserves a small area at the end of framebuffer memory for a 64x64 two-bit cursor image, converts fbdev cursor masks/images into Mach64 cursor encoding, and installs the cursor callback into the driver's fb operations.

## Important APIs and Data Structures

- `aty_init_cursor(struct fb_info *info, struct fb_ops *atyfb_ops)` reserves cursor memory, maps or points `info->sprite.addr`, configures sprite alignment/flags, and assigns `atyfb_ops->fb_cursor`.
- `atyfb_cursor(struct fb_info *info, struct fb_cursor *cursor)` handles enable, position, colors, and image/shape updates.
- `cursor_bits_lookup[16]` expands 4 bits of input image/mask data into the two-bit-per-pixel cursor encoding.
- `comp()` helps preserve transparent padding when cursor width is not byte-aligned.
- Cursor hardware registers used here include `GEN_TEST_CNTL`, `CUR_OFFSET`, `CUR_HORZ_VERT_OFF`, `CUR_HORZ_VERT_POSN`, `CUR_CLR0`, and `CUR_CLR1`.

## Control Flow

- Initialization subtracts one page from `info->fix.smem_len` so the cursor storage is hidden from normal framebuffer use, then selects the cursor backing address differently for SPARC, big-endian, and little-endian builds.
- On each cursor call, the driver rejects access when SPARC mmap ownership blocks it or when the device is asleep.
- The enable path toggles `HWCURSOR_ENABLE` in `GEN_TEST_CNTL`.
- Position updates subtract the hotspot and current framebuffer offsets, clamp negative positions to zero, and convert negative screen coordinates into hardware cursor offsets. In doublescan mode, y position and visible height are doubled.
- Colormap updates convert fbdev cmap entries into the hardware foreground/background cursor color registers.
- Shape/image updates clear the entire 1024-byte cursor area to transparent encoding, then walks image and mask data line by line. `ROP_XOR` uses `image xor mask`; `ROP_COPY` uses `image and mask`; partial-byte widths are padded as transparent.

## Dependencies

- Uses fbdev cursor, sprite, and pixmap structures plus I/O helpers such as `fb_memset_io()` and `fb_writeb()`.
- Uses Mach64 register definitions and `aty_st_le32()`, `aty_ld_le32()`, and `wait_for_fifo()`.
- Depends on `struct atyfb_par` fields including `asleep`, `mmaped` on SPARC, and `crtc.gen_cntl`.
- Has platform-specific cursor memory mapping for SPARC and big-endian systems.

## Integration Points

- `atyfb_base.c` calls `aty_init_cursor()` during initialization for integrated CT-family chips when acceleration is enabled.
- The function mutates the shared `fb_ops` instance by installing `fb_cursor`, so fbcon cursor operations enter this file after initialization.
- Cursor memory reservation reduces reported framebuffer memory and must happen before userspace relies on `fix.smem_len`.
- The acceleration reset path also touches `GEN_TEST_CNTL`; cursor and engine enable bits must remain coherent.

## Risks

- The cursor storage address is computed with platform-specific aperture assumptions; mistakes can point at visible framebuffer memory or unmapped memory.
- `info->fix.smem_len` is reduced by a page without a matching restore in this file, so initialization ordering matters.
- The cursor image conversion assumes maximum hardware cursor format and a 1024-byte backing store; oversized fbdev cursor dimensions would rely on caller/core constraints.
- The color conversion uses low 8 bits from cmap entries after shifting by byte positions, so unexpected cmap formats could produce wrong cursor colors.
- Mutating a global fb_ops cursor pointer can be surprising if devices with different cursor capabilities coexist.

## Test and Build Signals

- Build coverage requires the CT-family cursor path and platform variants for little-endian, big-endian, and SPARC if those are supported.
- Runtime tests should cover cursor enable/disable, hotspot handling, negative x/y positions, panning offsets, doublescan modes, color changes, `ROP_COPY`, `ROP_XOR`, and non-multiple-of-eight cursor widths.
- Visual checks should confirm the last page of VRAM is not displayed as normal framebuffer content and that cursor updates do not corrupt text or graphics.

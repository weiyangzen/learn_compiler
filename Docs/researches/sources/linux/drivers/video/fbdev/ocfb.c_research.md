# Research: sources/linux/drivers/video/fbdev/ocfb.c

## Purpose
`ocfb.c` implements a platform fbdev driver for the OpenCores VGA/LCD 2.0 controller. It allocates a coherent framebuffer, programs controller timing and base-address registers, supports palette/pseudo-palette color programming, and registers a simple packed-pixel framebuffer.

## Important APIs/Data Structures
The private `struct ocfb_dev` embeds `struct fb_info`, controller MMIO base, endian flag, framebuffer DMA physical/virtual addresses, and a 256-entry pseudo palette. Register constants cover control, timing, framebuffer address, and palette space. `ocfb_ops` uses default IOMEM fb operations plus `ocfb_setcolreg()`. A default 640x480@60 mode is provided, and `mode_option` can override it.

## Control Flow
`ocfb_init()` parses boot options in built-in mode and registers a platform driver matched by `compatible = "opencores,ocfb"`. `ocfb_probe()` allocates private state, chooses a mode via `fb_find_mode()`, initializes `var` and `fix`, maps registers, allocates coherent framebuffer memory, clears it, calls `ocfb_setupfb()` to disable the display, program framebuffer base, detect MMIO endian behavior, program horizontal/vertical timing and frame length, select bpp control bits, and enable output. It then allocates a cmap and registers the framebuffer. Remove unregisters, frees cmap and DMA memory, disables display, and clears driver data.

## Dependencies
The driver depends on platform devices, OF matching, fbdev helpers, coherent DMA allocation, MMIO accessors including big-endian variants, and kernel module/init infrastructure.

## Integration Points
Device-tree matching binds the driver to OpenCores VGA/LCD hardware. User space sees a standard fbdev node with default IOMEM operations. The controller sees a DMA-coherent framebuffer address programmed into `OCFB_VBARA`.

## Risks
`ocfb_setupfb()` logs unsupported bpp only as an error and still proceeds with the default 8 bpp config path. The driver does not implement `fb_check_var`/`fb_set_par`, so runtime mode changes are not actively revalidated or reprogrammed through fbdev callbacks. Endian detection depends on writing and reading back the framebuffer base register.

## Test/Build Signals
Build requires platform, OF, DMA, and fbdev support. Runtime success is framebuffer registration with a valid compatible node and visible output. Tests should cover default and `mode_option` modes, 8/16/24/32 bpp color layout, palette writes, endian detection on little- and big-endian controller configurations, and cleanup after probe failures.

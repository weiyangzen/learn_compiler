# Research: sources/linux/drivers/video/fbdev/sbuslib.c

## Purpose
`sbuslib.c` provides shared helper routines for SBUS framebuffer drivers on SPARC-like systems. It fills default fb variable geometry from Open Firmware properties, maps device-specific mmap regions into userspace, implements Sun framebuffer ioctl compatibility for type and colormap operations, and exports those helpers to other fbdev drivers.

## Important APIs and Data Structures
- `sbusfb_fill_var()` initializes `fb_var_screeninfo` width, height, virtual dimensions, and bpp from OF node properties.
- `sbusfb_mmap_helper()` maps logical framebuffer offsets described by an array of `struct sbus_mmap_map` to physical SBUS/iomem PFNs.
- `sbusfb_ioctl_helper()` handles `FBIOGTYPE`, `FBIOPUTCMAP_SPARC`, and `FBIOGETCMAP_SPARC`.
- `sbusfb_compat_ioctl()` translates selected 32-bit compat framebuffer ioctls when `CONFIG_COMPAT` is enabled.
- `sbusfb_mmapsize()` interprets sentinel/negative map sizes, where negative values scale by framebuffer size.

## Control Flow
- `sbusfb_fill_var()` zeroes the caller-provided var and reads `width`/`height` OF integer properties, defaulting to `1152x900`.
- `sbusfb_mmap_helper()` rejects non-shared mappings and oversized offsets, makes the VMA decrypted/noncached, scans each requested page for a matching map entry, computes the physical offset with the SPARC v9 iospace bit when needed, and calls `io_remap_pfn_range()` for matching spans.
- `sbusfb_ioctl_helper()` switches on ioctl command: `FBIOGTYPE` copies framebuffer identity/geometry/depth/size to userspace, put-cmap reads 8-bit user color components and calls `fb_set_cmap()` one entry at a time, and get-cmap copies high-byte cmap values back to userspace after bounds checking.
- Compat ioctl forwards many commands to the driver's native ioctl and converts 32-bit fbcmap structures for put/get cmap operations.

## Dependencies
- Depends on fbdev core, Open Firmware property helpers, memory remapping APIs, usercopy helpers, compat support, and SPARC framebuffer ioctl definitions from `<asm/fbio.h>`.
- `MK_IOSPACE_PFN()` and `io_remap_pfn_range()` tie mapping behavior to SBUS/SPARC I/O space conventions.

## Integration Points
- Exports symbols for use by SBUS framebuffer drivers.
- The companion header provides macros for composing fb_ops with these helpers.
- Bridges legacy SunOS/Solaris-style framebuffer ioctls with Linux fbdev cmap and geometry state.

## Risks
- `FBIOGTYPE` writes both `0` and then `fb_size` to `fb_cmsize`; the first write is redundant and may reflect old code confusion.
- `sbusfb_mmap_helper()` silently skips pages that do not match map entries, potentially leaving parts of a requested VMA unmapped instead of failing immediately.
- Per-entry colormap update loops can partially apply changes before an error.
- Correct mmap behavior depends on each driver supplying an accurate terminating map table.

## Test and Build Signals
- Build requires SBUS/SPARC framebuffer support and the relevant asm fbio definitions; compat paths require `CONFIG_COMPAT`.
- Unit-like validation can exercise `sbusfb_fill_var()` with OF nodes that do and do not provide width/height.
- Runtime validation requires SBUS fb hardware or emulation: mmap should expose expected framebuffer/control regions, and legacy cmap/type ioctls should match device geometry and colormap state.

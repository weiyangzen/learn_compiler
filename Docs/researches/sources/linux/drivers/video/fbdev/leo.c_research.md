# Research: sources/linux/drivers/video/fbdev/leo.c

## Purpose

This file implements the Sun LEO framebuffer driver for SBus/Open Firmware systems. It maps LEO register windows, initializes window IDs and drawing state, handles palette and blanking, exposes SBus mmap/ioctl compatibility, and registers a platform fbdev driver.

## Important APIs/Data Structures

- `leo_ops` combines generic SBus fb operations with LEO-specific `setcolreg`, `blank`, and `pan_display`.
- Register-offset macros describe LEO control, draw, cursor, and framebuffer windows.
- Structs model cursor registers, kernel command registers, LC/LD user/kernel regions, and SS0/SS1 draw registers.
- `struct leo_par` stores mapped register pointers, a spinlock, current extent, 256-entry CLUT data, blanking flags, and SBus I/O space.
- `leo_mmap_map[]` maps SBus-visible virtual offsets to physical register/framebuffer windows.

## Control Flow

Probe allocates `fb_info`, fills variable state from Open Firmware, fixes RGB fields, computes framebuffer length, maps all required LEO register windows and SS0 framebuffer memory, initializes fbops and pseudo palette, initializes WIDs, initializes hardware drawing state, unblanks, allocates a 256-entry colormap, fills fixed info, registers the framebuffer, and stores driver data.

`leo_switch_from_graph()` is the central state reset path. It programs draw registers, clears/fills state, sets the address space for generic cfb access, and hides the hardware cursor. `leo_pan_display()` uses this reset path and rejects nonzero offsets. `leo_setcolreg()` updates the full CLUT through the LX kernel command path under a spinlock. `leo_blank()` toggles display enable in the kernel CSR.

## Dependencies

The file depends on platform/OF infrastructure, fbdev, SBus helper macros from `sbuslib.h`, and Sun framebuffer ioctl definitions from `asm/fbio.h`. Register access uses `sbus_readl` and `sbus_writel`.

## Integration Points

The platform driver matches Open Firmware nodes named `SUNW,leo`. `FB_DEFAULT_SBUS_OPS(leo)` binds the local `leo_sbusfb_mmap()` and `leo_sbusfb_ioctl()` helpers into fbdev operations. `sbusfb_ioctl_helper()` reports `FBTYPE_SUNLEO` and a 32-bit depth to legacy user space.

## Risks

Most hardware operations are register-level and protected only by a spinlock around shared LX/kernel state. CLUT updates rewrite all 256 entries for each single-register set. `leo_wait()` is a bounded busy wait and silently returns after timeout. Panning is not real panning; it is used to catch transitions out of graphics mode.

## Test/Build Signals

Build signals include successful compilation on SBus-capable configurations with OF and fbio support. Runtime signals include probe logging the OF node and address, successful mmap/ioctl compatibility for Sun framebuffer users, visible unblanked output, correct colormap updates, and clean removal with every mapped register window unmapped.

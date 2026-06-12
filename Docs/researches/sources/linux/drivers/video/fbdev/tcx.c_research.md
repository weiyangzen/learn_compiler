# Research: sources/linux/drivers/video/fbdev/tcx.c

## Purpose
`tcx.c` is the fbdev platform driver for Sun TCX framebuffers. It supports 8-bit TCX devices and 24-bit-capable TCX devices that still expose an 8-bit pseudocolor fbdev surface plus legacy SBUS mmap/ioctl compatibility.

## Important APIs/Data Structures
The driver models TCX hardware with `struct tcx_tec`, `struct tcx_thc`, and `struct bt_regs` for TEC, timing/cursor controller, and Brooktree DAC registers. `struct tcx_par` stores mapped register pointers, a control-plane pointer, blanking flags, SBUS address-space information, mmap-map entries, and the `lowdepth` mode flag.

`tcx_ops` uses `FB_DEFAULT_SBUS_OPS(tcx)` and supplies `tcx_setcolreg()`, `tcx_blank()`, and `tcx_pan_display()`. The SBUS mmap map describes legacy offsets such as `TCX_RAM8BIT`, `TCX_RAM24BIT`, `TCX_CONTROLPLANE`, `TCX_TEC`, `TCX_BTREGS`, and `TCX_THC`.

## Control Flow
`tcx_init()` checks `tcxfb` fb options and registers a platform driver for OF nodes named `SUNW,tcx`. Probe allocates `fb_info`, determines low-depth mode from the `tcx-8-bit` property, fills variable screeninfo from OF data, computes memory length from `linebytes`, maps TEC/THC/DAC/framebuffer resources, optionally maps the 24-bit control plane, rewrites mmap entries for low-depth devices, initializes Brooktree DAC control registers, resets the control plane, unblanks display, allocates and applies the color map, fills fixed info, registers the framebuffer, and saves drvdata.

Color updates write DAC address and RGB data registers under a spinlock. Blanking manipulates THC video and sync-disable bits. Pan-display is used as a reset hook to clear the control plane when switching display state.

## Dependencies
The file depends on OF platform devices, Sun SBUS framebuffer helpers from `sbuslib.h`, `asm/fbio.h` TCX mmap constants, SPARC I/O accessors, fbdev core, and Brooktree-style DAC programming.

## Integration Points
OF matching binds `SUNW,tcx` nodes. Userspace can use regular fbdev operations plus Sun legacy mmap/ioctl paths implemented by `tcx_sbusfb_mmap()` and `tcx_sbusfb_ioctl()`. Remove unregisters the framebuffer, deallocates the color map, unmaps all mapped resources, and releases `fb_info`.

## Risks
The full-depth path clears the control plane by iterating over `info->fix.smem_len` 32-bit entries, so length interpretation is critical. Mmap resource index remapping is subtle and tied to OF resource ordering. Low-depth mode deliberately disables several mmap regions. Blanking state only records normal blanking, while some VESA suspend cases just set sync-disable bits. Register access ordering and SBUS address-space flags must match old userspace expectations.

## Test/Build Signals
Build needs SPARC OF/SBUS fbdev support. Runtime checks should include probe/remove on 8-bit and 24-bit TCX nodes, OF `linebytes` handling, color-map writes, blank/unblank and sync suspend modes, control-plane reset through pan-display, legacy mmap offsets, `FBTYPE_TCXCOLOR` ioctl behavior, and low-depth mmap entries being disabled.

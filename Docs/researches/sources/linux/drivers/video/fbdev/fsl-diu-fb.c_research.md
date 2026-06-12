# Research: sources/linux/drivers/video/fbdev/fsl-diu-fb.c

## Purpose
`fsl-diu-fb.c` implements the Freescale Display Interface Unit framebuffer driver. It supports one base plane plus four additional AOIs across planes 1 and 2, allocates per-AOI framebuffer memory, programs DIU descriptors and timing registers, uses EDID or built-in modes, supports monitor-port selection, implements hardware cursor handling, and exposes custom ioctls for pixel format, AOI placement, alpha, chroma key, and optional gamma.

## Important APIs/Data Structures
`struct mfb_info` is per-AOI state: index, display ID, registration state, pseudo-palette, area descriptor pointer, global alpha, open count, AOI display offsets, and parent pointer.

`struct fsl_diu_data` is the per-device state allocated coherently and 32-byte aligned. It contains five `fb_info` objects, five `mfb_info` objects, IRQ, monitor port, DIU register mapping, dummy AOI buffer/descriptor, real area descriptors, gamma table, cursor buffers, EDID data, and sysfs monitor attribute.

`fsl_diu_ops` exposes fbdev callbacks for mode validation, set_par, setcolreg, pan, ioctl, open/release, and cursor. The file also uses platform-provided `diu_ops` for pixel clock, monitor port, gamma, pixel format, and boot-memory release integration.

## Control Flow
Module init parses boot/module options, requires `diu_ops.set_pixel_clock`, optionally prepares cache-coherency displacement data, and registers an OF platform driver. Probe allocates coherent device state, initializes all AOI descriptors and `fb_info` objects, copies EDID from the device tree when present, maps DIU registers, obtains IRQ, initializes dummy descriptors, disables stale interrupts, requests the IRQ, installs all five framebuffers, creates a `monitor` sysfs attribute, and stores driver data.

`install_fb()` selects the mode database. Plane 0 uses EDID-derived modes when available and falls back to the internal database; secondary AOIs start at 320x240. `fsl_diu_check_var()` normalizes virtual resolution, offsets, supported bpp, color bitfields, and AOI bounds. `fsl_diu_set_par()` allocates or reallocates framebuffer memory, fills area descriptor fields, chooses pixel format, disables chroma key, and updates global LCD timing for plane 0.

Open/release reference counts control when an AOI descriptor is linked into or removed from the DIU descriptor chain. The interrupt handler restarts DIU mode after underrun and optionally performs cache displacement work on vsync for non-coherent caches.

## Dependencies
The driver depends on fbdev, DMA/coherent allocation, OF address/IRQ helpers, Freescale SoC support, `linux/fsl-diu-fb.h`, local `edid.h`, userspace copy helpers, and platform `diu_ops`. It uses big-endian register accessors and little-endian descriptor fields.

## Integration Points
Device tree compatible strings bind `fsl,diu` and optionally `fsl,mpc5121-diu`. EDID data can come from an `edid` property. Userspace integrates through five `/dev/fb*` devices, custom MFB ioctls, `monitor` sysfs, mmap through default virtual framebuffer helpers, and hardware cursor callbacks.

## Risks
The driver manages multiple AOI descriptor chains with shared global DIU state, so open/release ordering and AOI overlap constraints are critical. Memory is allocated with `alloc_pages_exact(GFP_DMA)`, so large or fragmented modes can fail. The underrun workaround restarts the display in interrupt context. Non-coherent cache handling is platform-specific and depends on CPU device-tree cache properties. Several ioctls directly mutate descriptor fields and rely on userspace providing valid values.

## Test/Build Signals
Build coverage requires Freescale DIU platform support and fbdev. Runtime signals include registration of five panels/AOIs, correct EDID or fallback mode selection, working monitor-port sysfs changes, correct plane/AOI positioning and alpha/chroma-key ioctls, cursor visibility and color, underrun interrupt recovery, suspend/resume restoration, and clean unregister/unmap/remove.

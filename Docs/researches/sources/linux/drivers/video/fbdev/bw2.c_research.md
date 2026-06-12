# Research: sources/linux/drivers/video/fbdev/bw2.c

## Purpose
`bw2.c` is the fbdev platform driver for Sun BWTWO monochrome framebuffers. It maps the framebuffer RAM and timing/control registers, chooses default timing register tables from monitor status, supports blanking, mmap, and Sun fb ioctl compatibility.

## Important APIs/Data Structures
`struct bw2_regs` maps the BWTWO control/status and timing registers, with an embedded Brooktree-style register group. `struct bw2_par` stores a spinlock, mapped register pointer, blanking flags, and SBUS IO-space tag. Timing tables such as `bw2regs_1600`, `bw2regs_ecl`, `bw2regs_analog`, `bw2regs_76hz`, and `bw2regs_66hz` are written during default-mode setup.

The fbdev operations are built with `FB_DEFAULT_SBUS_OPS(bw2)` plus `bw2_blank()`. The driver binds Open Firmware nodes named `bwtwo`.

## Control Flow
Module init optionally exits if `bw2fb` options disable the driver, then registers a platform driver. Probe allocates `fb_info`, fills `var` from the OF node, maps BWTWO registers at offset `0x400000`, optionally writes default timing tables if OF lacks explicit width, maps framebuffer RAM, unblanks the display, initializes fixed fb metadata, and registers the framebuffer. Remove unregisters and unmaps resources.

## Dependencies
The driver depends on fbdev, Open Firmware/platform device probing, SBUS framebuffer helpers from `sbuslib.h`, SPARC fb ioctl constants from `<asm/fbio.h>`, and SBUS read/write helpers from `<asm/io.h>`.

## Integration Points
The device tree supplies resource ranges, `linebytes`, and optional `width`. Userspace uses `/dev/fb*`, mmap through `sbusfb_mmap_helper()`, and legacy Sun ioctls through `sbusfb_ioctl_helper()`. The hardware monitor/status bits determine fallback timing when firmware does not provide geometry.

## Risks
Default timing programming is based on status-register decoding and static magic tables; unsupported monitor IDs return errors or skip programming for no-connection. The driver has no color-map path because it is mono. Register and framebuffer offsets assume Sun OBIO/SBUS layout. Blanking toggles only the video-enable bit, so deeper power management is not implemented.

## Test/Build Signals
Build coverage needs SPARC/SBUS fbdev support. Runtime signals include successful OF match for `bwtwo`, correct `linebytes` and memory length, proper unblank/blank transitions, mmap compatibility, and expected `FBTYPE_SUN2BW` ioctl responses.

# Research: sources/linux/drivers/video/fbdev/goldfishfb.c

## Purpose
This file implements the fbdev driver for the Goldfish virtual platform framebuffer. It allocates a DMA-coherent double-height framebuffer, exposes a 16 bpp fbdev surface, and communicates base, rotation, and blanking changes to virtual hardware registers.

## Important APIs/data structures
- Register offsets such as `FB_GET_WIDTH`, `FB_SET_BASE`, `FB_SET_ROTATION`, and `FB_INT_ENABLE` define the virtual device protocol.
- `struct goldfish_fb` embeds `struct fb_info`, MMIO base, IRQ, spinlock, waitqueue, base-update counter, rotation state, and a 16-entry pseudo palette.
- `goldfish_fb_interrupt()` acknowledges base-update completion by reading status, incrementing a counter, and waking waiters.
- fbdev callbacks implement colormap conversion, strict mode validation, rotation updates, panning, and blanking.

## Control flow
Probe allocates driver state, maps the platform resource, obtains IRQ, reads width/height/physical dimensions from registers, initializes fbdev fixed/variable data, allocates coherent framebuffer memory sized for two screens, applies the initial mode, registers the IRQ, enables base-update interrupts, writes the initial base through pan-display, and registers fbdev. Panning writes the physical base plus y-offset and waits briefly for the interrupt counter to change. Remove unregisters fbdev, frees IRQ, releases coherent memory, and frees state.

## Dependencies
The driver depends on platform devices, MMIO resources, DMA coherent allocation, fbdev, interrupts, wait queues, spinlocks, OF matching, and optional ACPI matching.

## Integration points
Device-tree compatible string is `google,goldfish-fb`; ACPI ID is `GFSH0004`. Userspace sees a normal fbdev device with `FB_DEFAULT_IOMEM_OPS`, y-panning, rotation constraints, and truecolor pseudo-palette support.

## Risks
Only 16 bpp is supported, and `goldfish_fb_check_var()` intentionally rejects most geometry changes. The pan path waits only `HZ / 15` for base-update completion and logs a timeout but returns success. Remove computes `framesize` from virtual dimensions, which must remain consistent with the allocation done at probe.

## Test/build signals
Build signals include OF/ACPI platform-driver registration. Runtime signals are successful width/height register reads, coherent memory allocation, interrupt delivery after `FB_SET_BASE`, visible panning over the double-height buffer, rotation register writes, and blank/unblank register writes.

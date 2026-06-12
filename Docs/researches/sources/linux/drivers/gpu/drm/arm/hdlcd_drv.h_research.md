# Research: sources/linux/drivers/gpu/drm/arm/hdlcd_drv.h

## Purpose
Defines the private HDLCD DRM device state and shared helpers used by the HDLCD driver files.

## Important APIs/Data Structures
- `struct hdlcd_drm_private` embeds `struct drm_device`, MMIO pointer, pixel clock, CRTC, primary plane pointer, IRQ number, and optional debug counters.
- `drm_to_hdlcd_priv()` and `crtc_to_hdlcd_priv()` recover the private structure from DRM objects.
- `hdlcd_write()` and `hdlcd_read()` wrap raw MMIO access.
- Declares `hdlcd_setup_crtc()` and `hdlcd_set_scanout()`.

## Control Flow
This header has no standalone runtime flow. It defines the state container and inline register accessors that the driver and CRTC implementation use during probe, atomic commits, IRQ handling, and teardown.

## Dependencies
- Requires DRM, clock, atomic counter, and MMIO types from included translation units.
- Register offsets come from `hdlcd_regs.h` in implementation files.

## Integration Points
- `hdlcd_drv.c` allocates `struct hdlcd_drm_private` with `devm_drm_dev_alloc()`.
- `hdlcd_crtc.c` uses the conversion macros to program registers from CRTC and plane callbacks.
- Debugfs and IRQ logic use the optional atomic counters in the private state.

## Risks
- The embedded `drm_device base` makes container conversion central; allocation must use the same layout expected by the macros.
- Inline MMIO helpers perform no range checking and assume `hdlcd->mmio` is valid and mapped.
- `hdlcd_set_scanout()` is declared here but not implemented in the listed files, so consumers depend on another translation unit or historical code paths.

## Test/Build Signals
- Build breaks quickly if private structure layout or helper declarations diverge from CRTC/driver implementation.
- Runtime failures would appear as invalid MMIO accesses or broken CRTC private-state lookup during probe or atomic commit.

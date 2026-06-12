# Research: sources/linux/drivers/gpu/drm/meson/meson_crtc.h

## Purpose
`meson_crtc.h` declares the Meson CRTC creation and IRQ entry points used by the Meson DRM driver.

## Important APIs/Data Structures
The header includes `meson_drv.h` for `struct meson_drm` and declares `int meson_crtc_create(struct meson_drm *priv)` and `void meson_crtc_irq(struct meson_drm *priv)`.

## Control Flow
There is no executable control flow. The driver calls `meson_crtc_create()` during bind/setup and `meson_crtc_irq()` from the top-level vsync interrupt handler.

## Dependencies
It depends on the shared Meson DRM state structure from `meson_drv.h` and on the implementation in `meson_crtc.c`.

## Integration Points
`meson_drv.c` includes this header to create the CRTC and route IRQs. Other Meson display files depend on the CRTC object through `priv->crtc` rather than directly through this header.

## Risks
The IRQ API assumes `priv->crtc` is initialized and points to the private CRTC wrapper. Calling it before CRTC creation or after teardown would be invalid.

## Test/Build Signals
Compilation of `meson_drv.c` and `meson_crtc.c` against the declarations is the build signal. Runtime signals are successful CRTC creation and vsync IRQ handling after driver bind.

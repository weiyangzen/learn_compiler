# Research: sources/linux/drivers/gpu/drm/meson/meson_crtc.c

## Purpose
`meson_crtc.c` implements the DRM CRTC for Amlogic Meson display hardware. It manages vblank enable/disable, atomic enable/disable/flush/begin, VPP/VIU register commits on vsync IRQ, OSD1 and VD1 plane enable paths, AFBC handling, and CRTC creation for GX/GXL/GXM/G12A families.

## Important APIs/Data Structures
`struct meson_crtc` embeds `struct drm_crtc`, stores a pending vblank event, points to `struct meson_drm`, holds function pointers for OSD1/VD1 and AFBC operations, tracks G12A VIU offset, and records forced/disabled vsync state.
The public APIs are `meson_crtc_create()` and `meson_crtc_irq()`. DRM callback tables include `meson_crtc_funcs`, `meson_crtc_helper_funcs`, and `meson_g12a_crtc_helper_funcs`.

## Control Flow
CRTC enable programs VPP postblend/OSD scope registers differently for G12A versus older hardware, then calls `drm_crtc_vblank_on()`. Disable turns vblank off, clears VIU enabled/commit flags, disables postblend on older hardware, and sends any pending inactive event.
Atomic begin moves a pending DRM event into `meson_crtc->event` after taking a vblank reference. Atomic flush sets OSD1 and VD1 commit flags so the next IRQ writes staged VIU/VPP state.
`meson_crtc_irq()` is called from the top-level IRQ. It writes staged OSD1 registers, configures canvas or AFBCD, enables OSD1, writes staged VD1/AFBC/canvas/scaler/blend registers, enables VD1, handles vblank unless disabled, and sends the stored vblank event.
CRTC creation allocates the Meson CRTC, initializes it with the primary plane, selects family-specific function pointers and helper callbacks, and stores it in `priv->crtc`.

## Dependencies
The file depends on DRM atomic/vblank/probe helpers, Meson canvas, and local Meson modules: plane, registers, VENC, VIU, RDMA, VPP, and OSD AFBCD. It uses `struct meson_drm` from `meson_drv.h` as the shared state container.

## Integration Points
`meson_drv.c` calls `meson_crtc_create()` during DRM device setup and routes the vsync IRQ to `meson_crtc_irq()`. Plane/overlay code stages register values in `priv->viu`; the CRTC IRQ path commits them atomically at vblank. AFBCD operations are provided through SoC match data in `meson_drv.c`.

## Risks
Large register batches are committed in IRQ context, so latency and ordering matter. `vsync_forced` keeps vsync enabled for AFBC cases, changing normal vblank-disable behavior. G12A and older families use different blend/VIU paths, so regressions can be SoC-specific. Pending event handling requires balanced vblank get/put and correct locking. Canvas configuration depends on staged address/stride/height values from plane code.

## Test/Build Signals
Build signals include successful linkage with Meson VIU/VPP/VENC/AFBCD helpers. Runtime signals include working vblank events, page flips completing, OSD1 and VD1 updates appearing only after commit flags, AFBC and linear canvas paths both displaying correctly, suspend/resume restoring display, and no IRQ-time warnings or missed vblank events.

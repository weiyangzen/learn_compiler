# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_crtc.c

## Purpose
Implements Verisilicon DC CRTC objects, display timing programming, pixel clock control, vblank enablement, and primary plane creation.

## Important APIs/Data Structures
`vs_crtc_init()` allocates `struct vs_crtc`, creates a primary plane through `vs_primary_plane_init()`, initializes DRM CRTC state, and installs helper callbacks. `vs_crtc_helper_funcs` and `vs_crtc_funcs` provide atomic enable/disable, mode validation/fixup, timing programming, page flip, and vblank hooks.

## Control Flow
Atomic enable prepares/enables the output pixel clock and turns vblank on. Disable turns vblank off and disables the clock. `mode_set_nofb` writes h/v size and sync registers, derives polarity from DRM mode flags, and sets pixel clock rate. Mode validation bounds total timing values and checks clock roundability.

## Dependencies
Uses DRM atomic/vblank helpers, managed DRM allocation, Linux clocks, regmap, `vs_crtc_regs.h`, `vs_dc_top_regs.h`, `vs_dc.h`, `vs_drm.h`, and `vs_plane.h`.

## Integration Points
Called per display output by `vs_drm_initialize()`. Vblank interrupt routing comes from `vs_drm_handle_irq()` and top-level IRQ enable bits. The primary plane created here is implemented by `vs_primary_plane.c`.

## Risks
Clock rounding affects adjusted mode timing. The timing register fields are limited to 15-bit values. Vblank on/off must match IRQ enable/disable or page flips and events can misbehave.

## Test/Build Signals
Build requires DRM CRTC helper APIs and clock/regmap support. Runtime signals include accepted modes, programmed pixel clock, vblank events, and correct primary plane scanout.

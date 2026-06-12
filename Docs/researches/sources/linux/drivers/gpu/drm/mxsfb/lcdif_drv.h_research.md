# Research: sources/linux/drivers/gpu/drm/mxsfb/lcdif_drv.h

## Purpose

This header defines the private driver contract for the i.MX8MP/i.MXRT LCDIFv3 DRM driver. It is the shared state boundary between the platform driver in `lcdif_drv.c` and the KMS implementation in `lcdif_kms.c`.

## Important APIs/Data Structures

- `struct lcdif_drm_private` stores MMIO base, the pixel/AXI/display-AXI clocks, IRQ number, owning `struct drm_device`, primary plane container, and single CRTC.
- `to_lcdif_drm_private()` retrieves the private object from `drm->dev_private`.
- `lcdif_kms_init()` is the initialization entry point implemented by `lcdif_kms.c`.

## Control Flow

The structure is allocated and populated during `lcdif_load()`. Once `lcdif_kms_init()` runs, the embedded primary plane and CRTC are registered with DRM and later consumed by bridge encoders, atomic helpers, vblank handling, and suspend/resume flows. Runtime paths use the same private pointer to reach registers and clocks.

## Dependencies

The header includes DRM bridge, CRTC, device, and plane declarations and forward-declares `struct clk`. It deliberately avoids exposing register definitions; register-level users include `lcdif_regs.h` separately.

## Integration Points

The private object integrates platform resource ownership with DRM object ownership. `lcdif_drv.c` fills resource fields and handles device lifetime, while `lcdif_kms.c` consumes the same fields for atomic enable/disable, format programming, mode programming, plane updates, and vblank control.

## Risks

All users rely on `drm->dev_private` containing a valid `struct lcdif_drm_private`; clearing it too early or accessing it before `lcdif_load()` completes would break most driver paths. The structure currently models only a primary plane, so adding i.MXRT overlay support will require coordinated changes to plane masks, KMS initialization, and IRQ/event behavior.

## Test/Build Signals

Compilation of both `lcdif_drv.c` and `lcdif_kms.c` is the main build signal because this header ties their types and function declarations together. Runtime validation is indirect: successful probe, CRTC creation, plane updates, and bridge attachment all confirm that the shared private state is correctly initialized.

# Research: sources/linux/drivers/gpu/drm/gma500/psb_irq.h

## Purpose

This header declares the gma500 interrupt and vblank API implemented in `psb_irq.c`. It gives the rest of the driver a compact interface for IRQ lifecycle management, per-CRTC vblank control, vblank counter reads, and pipe status interrupt bit management.

## Important APIs/Data Structures

- IRQ lifecycle functions: `gma_irq_preinstall()`, `gma_irq_postinstall()`, `gma_irq_install()`, and `gma_irq_uninstall()`.
- Vblank functions: `gma_crtc_enable_vblank()`, `gma_crtc_disable_vblank()`, and `gma_crtc_get_vblank_counter()`.
- Pipe status helpers: `gma_enable_pipestat()` and `gma_disable_pipestat()`.
- Forward declarations cover `struct drm_crtc` and `struct drm_device`; `struct drm_psb_private` is referenced by pointer and must be visible to users through other included headers.

## Control Flow

This file has no runtime control flow. It establishes call boundaries: device setup calls install/uninstall routines, DRM vblank hooks call the CRTC helpers, and display code can toggle pipe status interrupt masks through the pipestat helpers.

## Dependencies

The declarations depend on DRM core types and the gma500 private device type. Source files including this header must include or otherwise know `struct drm_psb_private` for the pipestat prototypes. The implementation depends on register definitions from the gma500 display and SGX register headers.

## Integration Points

- Device initialization and teardown code use the IRQ lifecycle declarations.
- DRM driver callback tables can reference the vblank functions.
- CRTC/page-flip paths coordinate with `gma_enable_pipestat()` and `gma_disable_pipestat()` to receive pipe events.

## Risks

- This header exposes low-level pipestat mutation. Callers must hold the right driver state expectations because the implementation touches shared interrupt masks and hardware registers.
- Missing a prototype update here when changing `psb_irq.c` would produce compile failures or mismatched declarations.
- The header does not document locking requirements; callers need to follow the implementation's `irqmask_lock` behavior.

## Test/Build Signals

- Build signal: files using gma500 IRQ hooks compile with these prototypes and no implicit declarations.
- Runtime signal: successful IRQ install/uninstall and functioning DRM vblank callbacks confirm the declared interface is wired correctly.

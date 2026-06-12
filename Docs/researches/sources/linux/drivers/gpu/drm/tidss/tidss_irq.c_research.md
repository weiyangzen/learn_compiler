# Research: sources/linux/drivers/gpu/drm/tidss/tidss_irq.c

## Purpose
Owns TIDSS IRQ installation, vblank enable/disable mask updates, IRQ dispatch, and IRQ mask restoration after runtime resume.

## Important APIs/Data Structures
Public APIs are `tidss_irq_enable_vblank`, `tidss_irq_disable_vblank`, `tidss_irq_install`, `tidss_irq_uninstall`, and `tidss_irq_resume`. Uses `tidss->irq_mask` guarded by `tidss->irq_lock` and DISPC IRQ pack/unpack helpers.

## Control Flow
Vblank enable/disable toggles VP even/odd vsync bits and writes the hardware mask. The interrupt handler reads and clears DISPC status under the lock, dispatches vblank, frame-done, and sync-lost events to CRTCs, and reports plane FIFO underflows to planes. Installation requests the IRQ and seeds the base mask for sync-lost, frame-done, and underflow monitoring.

## Dependencies
Depends on platform IRQs, DRM device/printing, and local CRTC, DISPC, driver, IRQ, and plane headers.

## Integration Points
Called by `tidss_drv.c` during probe/remove and by DRM vblank callbacks through CRTC code. DISPC runtime resume calls `tidss_irq_resume`.

## Risks
IRQ mask and hardware status must remain synchronized across runtime PM. Handler assumes CRTC and plane arrays are populated before IRQ install. Vblank masking relies on correct VP IDs.

## Test/Build Signals
Runtime signs include functional vblank events, frame-done events, no unhandled IRQ storms, and meaningful underflow/sync-lost logs under error conditions.

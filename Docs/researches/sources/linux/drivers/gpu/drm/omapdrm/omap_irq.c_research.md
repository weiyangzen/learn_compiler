# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_irq.c

## Purpose
Provides interrupt management for the OMAP DRM driver, including vblank/framedone enablement, wait objects for arbitrary IRQ masks, DISPC IRQ installation, and runtime IRQ dispatch to CRTCs and error handlers.

## Important APIs/data structures
- `struct omap_irq_wait` stores a list node, waitqueue, IRQ mask, and remaining count.
- Public APIs include `omap_irq_wait_init()`, `omap_irq_wait()`, `omap_irq_enable_framedone()`, `omap_irq_enable_vblank()`, `omap_irq_disable_vblank()`, `omap_drm_irq_install()`, and `omap_drm_irq_uninstall()`.
- `priv->wait_lock`, `priv->wait_list`, `priv->irq_mask`, and `priv->irq_enabled` are the central state fields.

## Control flow
- `omap_irq_update()` recomputes hardware interrupt enables from the base driver mask plus all live wait masks and writes them to DISPC.
- Wait initialization allocates a wait object, links it under `wait_lock`, and updates IRQ enables. Waiting sleeps until the count reaches zero or timeout, then removes the wait object and updates IRQ enables again.
- Vblank and framedone enable/disable mutate `priv->irq_mask` under the spinlock and update DISPC.
- The IRQ handler reads and clears DISPC status, flushes the posted clear, dispatches vsync to DRM vblank plus CRTC vblank hooks, reports sync-lost and framedone events to CRTC hooks, logs OCP and FIFO-underflow errors, and wakes matching wait objects.
- IRQ install initializes wait state, seeds the base mask with OCP, underflow, and sync-lost IRQs, clears stale status, and registers the handler.

## Dependencies
Depends on DRM vblank/print helpers and OMAP DISPC/CRTC abstractions exposed through `omap_drv.h`. Uses Linux wait queues, spinlocks, ratelimit helpers, and DISPC IRQ register helpers.

## Integration points
CRTC code calls vblank and framedone toggles and receives IRQ callbacks through `omap_crtc_vblank_irq()`, `omap_crtc_error_irq()`, and `omap_crtc_framedone_irq()`. DRM core uses the vblank enable/disable hooks. Modeset or hardware-control paths can use `omap_irq_wait_*()` to wait for specific DISPC IRQ bits.

## Risks
`omap_irq_wait_init()` does not check allocation failure before initializing the wait object. Timeout returns `-1` rather than a standard errno. `omap_irq_update()` assumes callers hold `wait_lock` and that DISPC runtime access is valid. Underflow logging is filtered by `priv->irq_mask`, so disabled underflow masks suppress diagnostics.

## Test/build signals
Build coverage comes from OMAP DRM with DISPC IRQ helpers available. Runtime signals include vblank counter progress, framedone callback delivery, wait timeout/success behavior, IRQ mask changes in debug logs, and ratelimited FIFO/OCP error reporting under fault injection or stressed scanout.

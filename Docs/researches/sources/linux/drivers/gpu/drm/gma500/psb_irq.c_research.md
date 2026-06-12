# Research: sources/linux/drivers/gpu/drm/gma500/psb_irq.c

## Purpose

This file implements interrupt setup, handling, teardown, and vblank control for the gma500 DRM driver. It handles display pipe events, ASLE/opregion events, SGX 2D/MMU interrupts, hotplug interrupts, and CRTC vblank enable/disable/counter operations.

## Important APIs/Data Structures

- Public entry points are `gma_irq_preinstall()`, `gma_irq_postinstall()`, `gma_irq_install()`, `gma_irq_uninstall()`, `gma_crtc_enable_vblank()`, `gma_crtc_disable_vblank()`, `gma_crtc_get_vblank_counter()`, `gma_enable_pipestat()`, and `gma_disable_pipestat()`.
- `dev_priv->vdc_irq_mask`, `dev_priv->pipestat[]`, `dev_priv->irqmask_lock`, `dev_priv->irq_enabled`, and `dev_priv->use_msi` hold interrupt state.
- Register selector helpers `gma_pipestat()` and `gma_pipeconf()` map pipe indices to pipe status/config registers.
- The IRQ handler uses VDC interrupt identity bits, SGX event status registers, and hotplug status registers from gma500 register headers.

## Control Flow

- Installation optionally enables MSI, rejects disconnected IRQs, calls `gma_irq_preinstall()` to mask/clear interrupt sources, registers `gma_irq_handler()` with `request_irq()`, and calls `gma_irq_postinstall()` to enable SGX, display, vblank, and hotplug sources.
- The top-level IRQ handler reads `PSB_INT_IDENTITY_R` under `irqmask_lock`, classifies display, SGX, and hotplug events, masks against `vdc_irq_mask`, dispatches handlers, acknowledges the VDC identity register, and returns `IRQ_HANDLED` only when work was done.
- Display events go through `gma_vdc_interrupt()`, which handles ASLE and pipe vblank flags. Pipe events read `PIPE*STAT`, clear sticky status bits with a bounded retry loop, call `drm_handle_vblank()`, and deliver pending page flip events.
- SGX events read status registers, log MMU fault requesters and fault address, then clear host event bits.
- Vblank enable verifies the pipe is enabled, updates the VDC mask, enables the pipe vblank status bit, and writes interrupt mask/enable registers. Disable reverses those steps.
- Uninstall disables hotplug, clears pipe vblank status enables, preserves non-display masks, writes mask/enable registers, clears pending identity bits, frees the IRQ, and disables MSI if used.

## Dependencies

This file depends on DRM core IRQ/vblank helpers, PCI IRQ/MSI APIs, gma500 power management (`gma_power_begin/end`), opregion ASLE handling, device ops for hotplug, and register access macros from `psb_drv.h`, `psb_intel_reg.h`, and `psb_reg.h`.

## Integration Points

- DRM vblank callbacks route through `gma_crtc_enable_vblank()`, `gma_crtc_disable_vblank()`, and `gma_crtc_get_vblank_counter()`.
- Page flip completion depends on `gma_pipe_event_handler()` sending `gma_crtc->page_flip_event` under `dev->event_lock`.
- Device-specific hotplug logic is delegated through `dev_priv->ops->hotplug` and `hotplug_enable`.
- Power management gates display register access during pipestat and vblank counter operations.

## Risks

- Interrupt masks are shared between display, SGX, and hotplug sources; wrong mask updates can lose interrupts or create storms.
- Pipe status bits are described as sticky and require repeated clearing. A change to that loop can leave vblank interrupts permanently asserted.
- Vblank counter reads combine unsynchronized high and low frame registers; the high-low-high loop is required to avoid torn counts.
- The handler marks display and SGX interrupts as handled based partly on pre-mask identity bits, so incorrect classification can hide shared IRQ issues.
- `gma_pipestat()` and `gma_pipeconf()` call `BUG()` on invalid pipe indices; callers must validate pipe count.

## Test/Build Signals

- Build signal: successful linkage against DRM vblank helpers, gma500 power helpers, and register macros.
- Runtime signal: `request_irq()` succeeds, vblank wait/page flip tests complete, hotplug events are observed, and no repeated "can't clear status bits" messages appear.
- Fault signal: SGX MMU fault logs show requester bits and fault addresses when the graphics block reports page or protection faults.

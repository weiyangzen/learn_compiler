# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_irq.h

## Purpose
This header declares the generation-specific display interrupt interface used by the parent IRQ code, display power code, vblank code, and diagnostics.

## Important APIs/Data Structures
- IRQ mask/update declarations for ILK, BDW+, IBX/PCH, and PIPestat paths.
- Vblank enable/disable declarations for i8xx, i915gm, i965, ILK, and BDW+.
- Master and handler entry points: `ilk_display_irq_master_disable()`, `ilk_display_irq_master_enable()`, `ilk_display_irq_handler()`, `gen8_de_irq_handler()`, and `gen11_display_irq_handler()`.
- Reset/postinstall declarations for legacy, ILK, VLV, Gen8, Gen11, and DG1 display IRQs.
- Power-well hooks: `gen8_irq_power_well_post_enable()` and `gen8_irq_power_well_pre_disable()`.
- Snapshot API: `intel_display_irq_snapshot_capture()` and `intel_display_irq_snapshot_print()`.

## Control Flow
The header has no implementation flow, but it exposes the sequence used by driver IRQ setup: reset, postinstall, handler dispatch, mask updates, vblank control, power-well reinitialization, and diagnostic snapshot capture.

## Dependencies
- `<linux/types.h>` for fixed-width integer and bool types.
- `intel_display_limits.h` for `enum pipe` and array dimensions.
- Forward declarations for DRM CRTC/printer and Intel display/snapshot types.

## Integration Points
- Included by `intel_display_driver.c` for early IRQ initialization and by parent IRQ code for generation-specific interrupt dispatch.
- Used by display power-well code to restore/reset pipe IRQ blocks as power domains transition.
- PIPestat and VLV error declarations support legacy interrupt paths outside this file.

## Risks
- The API surface is large and generation-specific; wrong caller selection can program incorrect interrupt registers.
- Functions that update masks assume callers hold `display->irq.lock` as documented in implementations.
- Snapshot allocation happens in atomic context, so consumers must handle null returns.

## Test/Build Signals
- Build/link coverage validates parity with `intel_display_irq.c`.
- Runtime validation includes interrupt postinstall/reset across supported display generations, vblank enable/disable, and error-state snapshot printing.

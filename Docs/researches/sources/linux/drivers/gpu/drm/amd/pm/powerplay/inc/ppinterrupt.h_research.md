# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/ppinterrupt.h

## Purpose

`ppinterrupt.h` defines the small interrupt-registration contract used by PowerPlay. It identifies thermal interrupt direction events and describes the callback signature and registration record for PowerPlay interrupt handlers.

## Important APIs/data structures

- `enum amd_thermal_irq` contains `AMD_THERMAL_IRQ_LOW_TO_HIGH`, `AMD_THERMAL_IRQ_HIGH_TO_LOW`, and `AMD_THERMAL_IRQ_LAST`.
- `irq_handler_func_t` is a callback type taking private context, a source ID, and an interrupt-vector entry pointer.
- `struct pp_interrupt_registration_info` stores the callback, callback context, registered interrupt source ID, and interrupt vector entry pointer.

## Control flow

There is no executable code. A hardware-manager backend can register handlers by filling `pp_interrupt_registration_info`; when an interrupt arrives, the event layer can call `call_back(context, src_id, iv_entry)`. Thermal event direction is communicated through `amd_thermal_irq` values.

## Dependencies

The header uses `uint32_t`, so fixed-width kernel integer types must be available in the including context. It otherwise has no local includes.

## Integration points

The `register_irq_handlers` callback in `struct pp_hwmgr_func` is the visible connection from `hwmgr.h` into this interrupt contract. Thermal management and other PowerPlay event paths can use the callback signature to bind ASIC-specific handlers to interrupt source IDs.

## Risks

The vector entry is a raw `const uint32_t *` with no length, so callback implementations must know the interrupt ring format externally. The registration record stores both `src_id` and `iv_entry`, but the callback also receives both, so ownership and freshness of `iv_entry` must be clear. Missing fixed-width type includes can produce compile failures if this header is included alone.

## Test/build signals

Build signals include successful type checking for interrupt handlers assigned to `irq_handler_func_t`. Runtime signals include correct registration through the hardware-manager callback, correct low-to-high/high-to-low thermal event classification, and safe handling of interrupt-vector pointers.

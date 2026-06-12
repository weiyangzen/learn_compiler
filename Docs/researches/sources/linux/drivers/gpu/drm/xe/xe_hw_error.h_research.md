# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_error.h

## Purpose
`xe_hw_error.h` declares the hardware error initialization and interrupt handling entry points.

## Important APIs/Data Structures
- `xe_hw_error_irq_handler(struct xe_tile *tile, const u32 master_ctl)` processes hardware error bits from a tile's master interrupt register.
- `xe_hw_error_init(struct xe_device *xe)` initializes hardware error/RAS handling and processes boot-time errors.
- Forward declarations cover `struct xe_tile` and `struct xe_device`.

## Control Flow
- Device initialization calls `xe_hw_error_init`.
- IRQ dispatch calls `xe_hw_error_irq_handler` when master control bits indicate hardware errors.

## Dependencies
- Includes `<linux/types.h>` for `u32`.
- Implementation depends on RAS, MMIO, survivability mode, and hardware error registers, but the header is intentionally minimal.

## Integration Points
- Included by top-level Xe initialization and IRQ handling code.
- Provides the boundary between generic interrupt dispatch and platform-specific hardware error decoding.

## Risks
- Callers must pass the `master_ctl` value corresponding to the tile being handled; stale or wrong values can miss or duplicate processing.
- Init is a no-op for unsupported device modes, so callers should not assume RAS state exists afterward.

## Test/Build Signals
- Build validation is prototype consistency with `xe_hw_error.c`.
- Runtime validation includes successful boot-time error processing and IRQ dispatch on supported discrete devices.

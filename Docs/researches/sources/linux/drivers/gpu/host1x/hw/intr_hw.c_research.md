# Research: sources/linux/drivers/gpu/host1x/hw/intr_hw.c

## Purpose
Implements hardware syncpoint-threshold interrupt handling and register programming for all generated host1x variants.

## Important APIs/data structures
Provides `host1x_intr_ops` with host sync initialization, threshold set, interrupt enable/disable, disable-all, and ISR callbacks.

## Control flow
The ISR reads pending threshold status in 32-bit or 64-bit chunks depending on architecture and hardware generation, disables/acks pending bits, and calls generic `host1x_intr_handle_interrupt()` for each syncpoint. Start-time setup programs legacy timeout/clock registers and, on HW8, routes syncpoint interrupt destinations across available IRQ lines.

## Dependencies
Depends on sync register macros from the selected hardware header, MMIO helpers, `host1x_intr_handle_interrupt()`, and clock-derived cycles-per-microsecond input.

## Integration points
The generic interrupt layer requests IRQs with this ISR and uses the ops to arm the nearest fence threshold per syncpoint.

## Risks
Status register grouping differs across 32-bit, HW6/HW7, and other 64-bit cases. Incorrect grouping can miss or misroute syncpoint interrupts.

## Test/build signals
Runtime signals include fence wakeups, no stuck waiters, and correct IRQ distribution on HW8. Build signals cover all `HOST1X_HW` macro branches.

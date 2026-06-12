# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_irq.h

## Purpose
Defines PXP interrupt bits and declares IRQ control/handler APIs.

## Important APIs/data structures
Defines termination, firmware-requested app termination, and state reset-complete bits, plus aggregate `GEN12_PXP_INTERRUPTS`. Declares handler, enable, and disable functions with no-op stubs when PXP is disabled.

## Control flow
Compile-time conditionals route callers to real functions or empty stubs. Runtime interpretation of bits is in `intel_pxp_irq.c`.

## Dependencies
Includes Linux types and forward declares `struct intel_pxp`.

## Integration points
Used by PXP core hardware lifecycle, session work trigger paths, and debugfs termination injection.

## Risks
Interrupt bit definitions must match KCR hardware. Missing a bit would prevent the session worker from invalidating or completing recovery.

## Test/build signals
Build configuration controls linkage. Runtime debugfs terminate and real KCR events validate bit handling.

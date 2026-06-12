# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_irq.h

## Purpose
This header declares GT IRQ handling APIs and inline helpers for engine IRQ dispatch.

## Important APIs/data structures
It defines `GEN8_GT_IRQS`, declares Gen11/Gen8/Gen6/Gen5 handler/reset/postinstall functions, and provides `intel_engine_cs_irq()` plus `intel_engine_set_irq_handler()`.

## Control flow
`intel_engine_cs_irq()` calls an engine's IRQ handler only when the IIR value is nonzero. `intel_engine_set_irq_handler()` publishes a new callback with `smp_store_mb()` to avoid races while interrupts are live during engine setup.

## Dependencies
It includes Linux types and `intel_engine_types.h`, and forward-declares `struct intel_gt`.

## Integration points
Platform IRQ code uses the declared handlers, while engine setup uses the inline setter to connect engine-specific interrupt callbacks.

## Risks
Engine IRQ handler updates occur while interrupts may be active; weakening the memory barrier could route interrupts to stale handlers. Callers must ensure engine pointers are valid before dispatch.

## Test/build signals
Compile coverage validates function signatures. Runtime signals are stable engine interrupt dispatch during engine initialization and teardown.

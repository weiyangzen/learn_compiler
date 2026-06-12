# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_breadcrumbs_types.h

## Purpose
This header defines `struct intel_breadcrumbs`, the shared state used to track request completion waiters and interrupt arming for an engine or virtual engine mask.

## Important APIs/Data Structures
- `struct intel_breadcrumbs` includes `kref ref`, `atomic_t active`, signaler lists, lockless signaled request list, IRQ lock/work state, `irq_enabled`, `irq_armed`, engine mask, IRQ engine pointer, and IRQ enable/disable callbacks.
- The leading comment documents the design goal: avoid waking every waiter on every user interrupt by delegating bottom-half work.

## Control Flow
The structure supports a two-stage flow: hardware/user interrupts queue `irq_work`, and the worker walks `signalers` plus `signaled_requests` to signal completed fences. `active`, `irq_enabled`, and `irq_armed` determine whether interrupts remain enabled across idle windows.

## Dependencies
- Linux `irq_work`, `kref`, `list`, `spinlock`, and type headers.
- `intel_engine_types.h` for engine masks and engine pointers.
- `intel_wakeref.h` for runtime-PM wakeref storage.

## Integration Points
- Embedded by reference in `intel_engine_cs` objects.
- Contexts link into `signalers` using `intel_context.signal_link`.
- Requests link into per-context signals and lockless signaled lists consumed by `intel_breadcrumbs.c`.

## Risks
- The structure mixes hardirq-protected fields, RCU list fields, and lockless lists; each field has specific locking rules.
- Incorrect `irq_armed` wakeref handling can leak runtime PM references or disable interrupts too early.
- The engine pointer can be absent for breadcrumbs not attached to physical hardware.

## Test/Build Signals
- Type-level validation comes from consumers compiling against the structure.
- Debug builds in `intel_breadcrumbs.c` assert empty lists and IRQ state during teardown.

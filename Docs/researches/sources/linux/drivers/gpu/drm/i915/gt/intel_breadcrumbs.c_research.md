# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_breadcrumbs.c

## Purpose
This file implements breadcrumb signaling, the bridge between GPU request completion interrupts and dma-fence callbacks. It tracks contexts with requests waiting for completion, lazily arms/disarms engine interrupts, and runs an `irq_work` bottom half to signal completed fences.

## Important APIs/Data Structures
- Lifecycle: `intel_breadcrumbs_create()`, `intel_breadcrumbs_reset()`, `__intel_breadcrumbs_park()`, and `intel_breadcrumbs_free()`.
- Request hooks: `i915_request_enable_breadcrumb()`, `i915_request_cancel_breadcrumb()`, and `intel_context_remove_breadcrumbs()`.
- Diagnostics: `intel_engine_print_breadcrumbs()`.
- Key lists: `intel_breadcrumbs.signalers`, each context's `ce->signals`, and lockless `signaled_requests`.

## Control Flow
When a request needs signaling, `i915_request_enable_breadcrumb()` checks whether it is active, locks the context signal list, and inserts it in seqno order. Completed requests may be moved directly to `signaled_requests`. `signal_irq_work()` drains the lockless completed list, walks signaler contexts under RCU, detects completed requests, removes them from signal lists, timestamps and signals dma fences, invokes callbacks outside the context signal lock, and lazily arms or disarms interrupts based on remaining waiters and active state.

## Dependencies
- Engine IRQ enable/disable helpers from `intel_engine_cs.c`.
- Context lifetime and signal locks from `intel_context`.
- Request state helpers, dma-fence callbacks, RCU lists, `irq_work`, and GT runtime PM wakerefs.

## Integration Points
- Engine objects own a `breadcrumbs` instance created during common engine setup.
- Final breadcrumb command emission in `gen8_engine_cs.c` writes seqnos and user interrupts that drive this software side.
- Request retirement and timeline retire hooks receive completion signals from this path.

## Risks
- RCU, spinlock, and request reference ordering are subtle; signaling callbacks can enqueue more signalers.
- Lazy IRQ disarming saves latency/power but can miss progress if state transitions are mishandled.
- `intel_context_remove_breadcrumbs()` spins until active signaling exits, so incorrect active accounting risks stalls.

## Test/Build Signals
- `GEM_BUG_ON()` checks validate empty lists and IRQ state during free/ordering.
- Tracepoints in dma-fence signaling provide runtime observability.
- Request completion, interrupt, hangcheck, and retirement selftests cover this path indirectly.

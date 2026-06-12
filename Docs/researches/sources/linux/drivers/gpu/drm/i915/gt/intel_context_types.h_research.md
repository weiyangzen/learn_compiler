# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_context_types.h

## Purpose
This header defines the core context data model for i915 GT submission: backend operations, context state, flags, runtime stats, GuC bookkeeping, breadcrumb signaling links, pinned resources, and parallel submission metadata.

## Important APIs/Data Structures
- `struct intel_context_ops` defines backend callbacks for allocation, pinning, revoke/close, request cancellation, enter/exit, scheduling disable, stats, reset, destroy, virtual and parallel context creation, and sibling lookup.
- `struct intel_context` stores engine, VM, GEM context pointer, signal lists, state VMA, ring, timeline, flags, watchdog, LRC descriptor/register state, runtime stats, pin/active state, SSEU, pinned context links, GuC state/id fields, destroyed-context link, and parallel context fields.
- Flag bits include allocation/valid/closed/banned/exiting, semaphore, no-preempt, GuC init, perma-pin, parking, low-latency, and own-state flags.

## Control Flow
The header defines data consumed by lifecycle code rather than executing flow. Operations pointers drive backend-specific behavior from generic context helpers. Lists and locks define how requests are signaled, how GuC submission tracks active/fenced requests, and how parent/child contexts are organized for parallel submission.

## Dependencies
- Linux averages, kref, list, mutex, types.
- i915 active and software fence types, engine types, SSEU, wakeref, and GuC FW interface definitions.

## Integration Points
- Used by virtually every GT submission component: engines, requests, GuC/execlists/ring backends, breadcrumbs, PM, heartbeat, and SSEU configuration.
- The `signal_link`/`signals` fields are consumed by `intel_breadcrumbs.c`.
- `pinned_contexts_link` is used by engine PM and reset of pinned kernel contexts.

## Risks
- Structure fields have different protection models: kref, RCU, spinlocks, timeline mutex, pin mutex, GuC locks, or immutable-after-create semantics.
- Changing flag assignments or layout-sensitive fields can break backend assumptions.
- Parallel context parent pointers intentionally lack a child-held reference and rely on pinning rules.

## Test/Build Signals
- Compile-time field access across the driver exposes most structural drift.
- Selftest-only fields support GuC scheduling failure injection.
- Runtime assertions in `intel_context.c`, breadcrumbs, and engine PM validate many invariants.

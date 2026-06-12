# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_context.h

## Purpose
This header is the main inline/API contract for i915 GPU contexts. It declares context lifecycle functions and defines helpers for pinning, timeline locking, active entry/exit, state flags, banning, and runtime accounting.

## Important APIs/Data Structures
- Public functions for init/fini, create/free, state allocation, SSEU reconfiguration, request creation, remote request preparation, active request lookup, ban/revoke, and runtime getters.
- Inline helpers for parent/child detection, pin locking, `intel_context_pin()`, `intel_context_unpin()`, active enter/exit, kref get/put, timeline lock/unlock, close/exiting/banned/semaphore flags, no-preempt and single-submission flags.
- Macros: `CE_TRACE`, `INTEL_CONTEXT_BANNED_PREEMPT_TIMEOUT_MS`, `PARENT_SCRATCH_SIZE`, and child iteration helpers.

## Control Flow
Most helpers are small state transitions. Fast pinning increments `pin_count` if already active; otherwise it calls the full pin path. Unpinning either directly drops a pin or hands the final pin to backend `sched_disable()`. `intel_context_enter()` and `intel_context_exit()` maintain `active_count`, acquire/release GT PM wakerefs, and call backend enter/exit hooks around timeline-protected activity.

## Dependencies
- Includes context types, engine types, ring/timeline types, GT PM, active tracking, and trace helpers.
- Uses backend function pointers in `intel_context_ops`.
- Assumes callers follow timeline mutex nesting for parent and child contexts.

## Integration Points
- Used across request creation, scheduling backends, engine PM, breadcrumbs, heartbeat, and reset code.
- The flag helpers define the shared meaning of context states across GuC and execlists paths.

## Risks
- Inline helpers encode concurrency rules; misuse can bypass full pinning or unpin too early.
- Parent pointer access is only safe while the parent is pinned.
- Timeline lock nesting for parallel contexts must match `child_index`.
- Flag semantics are shared with backend code and must stay stable.

## Test/Build Signals
- `GEM_BUG_ON()` and lockdep annotations catch misuse in debug builds.
- Compile-time consumers quickly expose signature or structure contract drift.
- Runtime trace output from `CE_TRACE` helps diagnose state transitions.

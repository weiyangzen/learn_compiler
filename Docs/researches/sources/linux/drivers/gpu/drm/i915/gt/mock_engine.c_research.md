# Research: sources/linux/drivers/gpu/drm/i915/gt/mock_engine.c

## Purpose
Implements a software-backed i915 engine for mock selftests. It gives request, context, scheduler, breadcrumb, reset, and completion behavior without real GPU hardware execution.

## Important APIs/Data Structures
- `mock_engine()`: allocates and minimally wires an `intel_engine_cs` inside `struct mock_engine`.
- `mock_engine_init()`: creates scheduler engine, execlists state, PM/retire support, breadcrumbs, and kernel context.
- `mock_engine_flush()`: completes all queued mock requests immediately.
- `mock_engine_reset()` and reset callbacks: provide reset hooks, including cancellation behavior.
- `mock_context_ops`: context allocation, pin/unpin, engine enter/exit, reset, and destroy methods.
- `mock->hw_queue`, `mock->hw_lock`, and `mock->hw_delay`: fake hardware queue and optional timer-delayed completion.

## Control Flow
`mock_engine()` allocates a `mock_engine`, fills the base engine fields and method pointers, installs it into the GT engine arrays, initializes the fake queue/timer, and registers a user-visible engine. `mock_engine_init()` then initializes scheduling, PM, retirement, breadcrumbs, and a kernel context whose timeline status page becomes the engine status page.

Request creation calls `mock_request_alloc()` to initialize per-request mock fields. Submission calls `mock_submit_request()`, which marks the request submitted, appends it to `hw_queue`, and either completes it immediately or arms `hw_delay`. `hw_delay_complete()` advances the head request and drains following zero-delay requests.

Context allocation creates a fake ring, GGTT VMA, and timeline; context destruction frees those resources after unpin. Reset cancellation marks scheduler and hardware-queue requests as EIO, submits/cancels as needed, clears the fake queue, and signals breadcrumbs.

## Dependencies
- GEM object/VMA creation for fake rings and status pages.
- `intel_context`, `intel_ring`, `intel_engine_pm`, scheduler, breadcrumb, and request APIs.
- Mock request fields from `selftests/mock_request.h`.
- Kernel list, spinlock, timer, kref, and allocation primitives.

## Integration Points
- Used by i915 mock selftests that need engine semantics without hardware.
- Exposes a normal `intel_engine_cs` surface, so request and context code can exercise production paths.
- Installs into `to_gt(i915)->engine[]` and `engine_class[][]`, making it discoverable by common engine iteration helpers.

## Risks
- It approximates hardware; tests that pass here may still fail on real execlists or GuC submission.
- Timer and queue locking must preserve request lifetime and breadcrumb signaling rules.
- Error paths in context allocation are sensitive because they allocate rings, VMAs, and timelines in stages.
- Reset cancellation must not leave requests linked on either scheduler or mock hardware queues.

## Test/Build Signals
- Mock selftests should catch lifecycle, request completion, and reset regressions.
- Lockdep, list debugging, refcount warnings, and request leak checks are important signals.
- Build failures usually indicate drift in `intel_engine_cs`, context ops, or request callback APIs.

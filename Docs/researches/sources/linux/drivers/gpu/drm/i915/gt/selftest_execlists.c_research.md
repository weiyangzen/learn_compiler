# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_execlists.c

## Purpose
Large live selftest suite for execlists submission. It stresses request submission, lite restore, preemption, timeslicing, resets, cancellation, user preemption, smoke workloads, and virtual engine behavior.

## Important APIs/Data Structures
- `intel_execlists_live_selftests()`: registers all execlists live subtests.
- Helpers `wait_for_submit()` and `wait_for_reset()` synchronize with execlists pending/active state and reset completion.
- `is_active()`: treats active, held, or initial-breadcrumb-started requests as active for submission checks.
- Reset helpers `engine_lock_reset_tasklet()` and `engine_unlock_reset_tasklet()` let tests hold tasklets while simulating engine reset paths.
- Preemption/cancellation structures such as `struct preempt_client`, `struct live_preempt_cancel`, and `struct preempt_smoke`.
- Virtual-engine helpers `nop_virtual_engine()`, `select_siblings()`, `mask_virtual_engine()`, `slicein_virtual_engine()`, `sliceout_virtual_engine()`, `preserved_virtual_engine()`, and `reset_virtual_engine()`.

## Control Flow
The suite begins with basic sanity: create spinner requests on each engine, ensure they start, end them, and flush. Lite-restore tests create pairs of contexts with poisoned rings to prove context switches and preemptive restores use the right ring head/tail state. Pin-rewind tests manipulate ring state before unpin/reuse to ensure stale ring head values are not trusted.

Reset and error tests create hanging or invalid requests, disable heartbeat as needed, take reset/tasklet ownership, hold active requests, invoke reset paths, verify guilty requests are marked EIO or held correctly, then release and flush. Error-interrupt tests submit good/bad command phases to validate fast invalid-command detection.

Timeslice tests construct semaphore waits, priority queues, rewinder requests, and no-preempt scenarios to verify preemption and timeslicing behavior when ELSP slots are occupied or dependency chains force tail rewinds. Busywait and general preemption tests use spinners and priority changes to validate that higher-priority work displaces lower-priority work without corrupting request ordering.

Later tests build cancellation cases, chain/gang preemption sequences, user-controlled preemption batches using CS GPRs and scratch buffers, randomized smoke workloads, and virtual engine scenarios. Virtual engine tests validate sibling selection, execution masks, timeslice fairness, GPR preservation across sibling engines, and reset handling when the physical engine differs from the virtual engine wrapper.

## Dependencies
- Execlists internals, engine heartbeat helpers, reset code, scheduler tasklets, request priorities, and engine masks.
- GEM internal objects, GGTT/VMAs, batch construction, ring commands, and scratch buffers.
- Selftest helpers: `igt_spinner`, `igt_live_test`, `igt_flush_test`, random utilities, software fences, and mock contexts.
- Prime-number iteration and jiffies helpers for stress loops and timeouts.

## Integration Points
- Runs through the live selftest framework on real hardware when logical ring contexts/execlists are available.
- Many tests skip GuC submission, missing reset support, missing preemption, missing timeslices, or old graphics versions as appropriate.
- Shared heartbeat helpers are used heavily to stop watchdog behavior from interfering with intentional stalls.

## Risks
- Extremely timing-sensitive; false failures can come from slow hardware, scheduling latency, or PM interactions.
- Tests manipulate internal scheduler/tasklet/reset state directly, so cleanup must restore heartbeat, request references, tasklets, and engine reset bits.
- Virtual engine tests depend on accurate engine masks and sibling class arrays.
- Intentional invalid commands, hangs, and reset forcing can wedge the GT if error handling regresses.

## Test/Build Signals
- Failures emit detailed `pr_err()`, `GEM_TRACE`, and `intel_engine_dump()` diagnostics tied to engine names and fence IDs.
- `igt_live_test_end()` and `igt_flush_test()` detect wedged engines or leaked GPU work after each scenario.
- Build breakage usually indicates changes in execlists internals, request scheduling attributes, heartbeat helpers, or GEM batch helper APIs.

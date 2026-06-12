# Research: sources/linux/drivers/dma-buf/st-dma-fence.c

## Purpose
Implements focused selftests for the core `dma_fence` API, covering signaling, callbacks, status/error semantics, waits, stub fences, and callback-vs-signal race behavior.

## Important APIs/data structures
- Mock fence support: `mock_fence()`, `mock_ops`
- Subtests:
  - `sanitycheck`
  - `test_signaling`
  - `test_add_callback`
  - `test_late_add_callback`
  - `test_rm_callback`
  - `test_late_rm_callback`
  - `test_status`
  - `test_error`
  - `test_wait`
  - `test_wait_timeout`
  - `test_stub`
  - `race_signal_callback`
- Supporting structs: `simple_cb`, `wait_timer`, `race_thread`
- Top-level entry: `dma_fence()`

## Control flow
Each subtest constructs simple mock fences with minimal ops and then exercises one part of the API, checking return codes and observable state transitions. The race test launches two kthreads that repeatedly publish fences via RCU, add callbacks before or after signaling, wait for callback completion, and report missed delivery if the callback/visibility contract breaks.

The top-level `dma_fence()` function logs the fence structure size and dispatches its subtest table through the shared harness.

## Dependencies
- Core fence API, timers, kthreads, RCU-safe fence access helpers, and the shared selftest harness.

## Integration points
- Validates the semantics implemented in `dma-fence.c`.
- Serves as one of the top-level entries listed in `selftests.h`.

## Risks
- The race test depends on timing-sensitive concurrent behavior and can expose rare regressions.
- Mock fences use minimal ops, so they validate the generic core more than any driver-specific wait/signaling backend.

## Test/build signals
- Build signal: linked only through `CONFIG_DMABUF_SELFTESTS`.
- Runtime signal: logs structure size and subtest execution names.
- Functional signal: explicitly checks callback delivery, late registration semantics, wait timeouts, and stub-fence behavior.

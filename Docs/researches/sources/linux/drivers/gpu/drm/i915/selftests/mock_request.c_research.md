# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_request.c

## Purpose
This file provides helpers for constructing and cancelling mock i915 requests in selftests.

## Important APIs/data structures
`mock_request(struct intel_engine_cs *engine, struct i915_gem_context *context, unsigned long delay)` creates a kernel context on an engine and submits a request with a supplied delay via `mock_engine`. `mock_cancel_request(struct i915_request *request)` cancels a request by delegating to the mock engine and returns whether cancellation succeeded.

## Control flow
Request creation first builds a kernel context for the engine. If that succeeds, it asks `mock_engine()` to create/queue a request. The context reference is dropped after request creation regardless of success. Cancellation converts the request engine to a mock engine and calls its cancel path.

## Dependencies
The file depends on `mock_request.h`, `gt/mock_engine.h`, kernel context creation, engine structures, and i915 request types.

## Integration points
Scheduler, GT, and GEM selftests can use this helper to get request objects without real hardware submission.

## Risks
The helper only models behavior supported by mock engines. It cannot prove correctness of real command submission, interrupts, or hardware completion. Context allocation failure must be handled by callers.

## Test/build signals
Runtime signal is that mock requests complete or cancel as expected and context references are not leaked.

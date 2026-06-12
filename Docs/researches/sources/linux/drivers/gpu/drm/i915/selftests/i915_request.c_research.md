# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_request.c

## Purpose
Provides mock, live, and performance selftests for i915 request creation, submission, waiting, cancellation, breadcrumb signaling, engine ordering, parallel dispatch, and latency measurement.

## Important APIs/Data Structures
- Request paths: `i915_request_create()`, `intel_context_create_request()`, `i915_request_add()`, `i915_request_wait()`, `i915_request_cancel()`, DMA fence callbacks.
- Helpers: `num_uabi_engines()`, `rcs0()`, `empty_batch()`, `recursive_batch()`, `emit_bb_start()`, `switch_to_kernel_sync()`.
- Stress structures: `smoketest`, `smoke_thread`, `parallel_thread`, `perf_stats`, `perf_series`, `p_thread`.
- Entrypoints: `i915_request_mock_selftests()`, `i915_request_live_selftests()`, `i915_request_perf_selftests()`.

## Control Flow
Mock tests create a mock GEM device and validate basic request add/wait/fence semantics, request rewind under simulated preemption, and a multi-threaded breadcrumb smoke test. Live tests iterate UABI engines to submit empty requests, cancel inactive/active/completed/reset requests, run empty and recursive batches across engines, and stress sequential/parallel engine ordering. Performance tests pin contexts, disable CPU latency states, pin GT frequency for latency measurements, emit timestamp/semaphore command streams, and report dispatch, semaphore, context switch, preemption, completion, series, and parallel throughput metrics.

## Dependencies
Depends on GEM internal allocation, GEM PM, mock contexts/devices, engine PM, heartbeat control, GT clock conversion, GT request helpers, scheduler heartbeat test helpers, `igt_live_test`, `igt_spinner`, `igt_flush_test`, `lib_sw_fence`, and deterministic random ordering.

## Integration Points
Registered as `requests` in both mock and live registries and as `request` in the perf registry. It is a central consumer of request, context, timeline, breadcrumb, engine PM, and scheduling APIs.

## Risks
The file intentionally stresses concurrency with kthread workers, software fences, DMA fences, and engine resets. Timeout values, heartbeat disabling, wedging on unrecoverable live failures, and PM state changes can affect later tests if teardown fails. Perf measurements rely on GPU timestamp semantics, semaphore support, engine stats availability, and stable CPU latency conditions.

## Test/Build Signals
Mock failures print request/fence wait state errors. Live failures may dump engine state, wedge the GT, or return `-ETIME`, `-EIO`, or `-EINVAL`. Perf tests print latency and busy/runtime summaries. Build failures usually reflect request, context, ring emission, or engine API changes.

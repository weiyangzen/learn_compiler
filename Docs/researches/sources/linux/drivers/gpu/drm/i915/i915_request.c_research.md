# Research: sources/linux/drivers/gpu/drm/i915/i915_request.c

## Purpose
`i915_request.c` implements the lifecycle of an i915 GPU request: allocation, dependency attachment, submission, unsubmission, cancellation, waiting, retirement, diagnostics, and module cache setup. It bridges Linux `dma_fence`, i915 software fences, engine backends, timelines, rings, breadcrumbs, semaphores, scheduler nodes, and GT reset/power behavior.

## Important APIs/data structures
Important exported APIs include `i915_request_create()`, `__i915_request_create()`, `__i915_request_commit()`, `i915_request_add()`, `i915_request_await_dma_fence()`, `i915_request_await_object()`, `i915_request_await_deps()`, `i915_request_await_execution()`, `__i915_request_submit()`, `__i915_request_unsubmit()`, `i915_request_cancel()`, `i915_request_retire()`, `i915_request_wait_timeout()`, `i915_request_show()`, and module init/exit. Static state includes `slab_requests`, `slab_execute_cbs`, `i915_fence_ops`, and `struct execute_cb`.

## Control flow
Creation pins an `intel_context`, allocates a request from a RCU-safe slab, obtains a timeline seqno, initializes the `dma_fence`, reserves ring space, and links into the timeline. Await functions add software-fence waits, scheduler DAG edges, semaphore waits, and external dma-fence callbacks. Commit emits the final breadcrumb, queues software fences, schedules by context priority, and tasklet/backend submission calls `engine->submit_request()`. Submit marks active, emits breadcrumbs, notifies execution callbacks, and arms breadcrumbs. Retirement requires completion, cancels watchdogs, signals fences, removes active tracking, unpins the context, finalizes scheduler nodes, and drops references.

## Dependencies
It depends on DMA fence arrays/chains, irq work, scheduler and RCU primitives, GT engine/ring/breadcrumb/reset/RPS helpers, `i915_sw_fence`, `i915_scheduler`, `i915_deps`, `i915_trace`, and context/timeline infrastructure.

## Integration points
Execbuf, engine submission backends, timeline ordering, object reservation waits, GuC/legacy submission, HuC delayed loading, breadcrumbs, RPS wait boosting, error capture, selftests, and debugfs/drm printers all integrate here.

## Risks
This file is highly concurrency-sensitive: RCU request reuse, lock ordering, callback races, semaphore overuse, fatal error propagation, watchdog references, and timeline ordering are all safety-critical. Allocation cannot use zeroing slabs because RCU readers may observe recycled request memory.

## Test/build signals
Build depends on module slab creation and included selftests under `CONFIG_DRM_I915_SELFTEST`. Runtime signals include request tracepoints, fence wait behavior, engine submission/retirement order, GPU reset recovery, and `i915_test_request_state()` diagnostics.

# Research: sources/linux/drivers/gpu/drm/i915/i915_request.h

## Purpose
`i915_request.h` declares the GPU request object and public request API used across i915. It defines request state flags, request lifetime helpers, wait flags, inline completion/start tests, timeline accessors, and the interface between request users and the implementation in `i915_request.c`.

## Important APIs/data structures
The core data structure is `struct i915_request`, which embeds a `dma_fence`, request lock, device/engine/context/ring/timeline references, scheduler node, software fences (`submit`, `semaphore`), timeline links, HWSP seqno pointers, breadcrumb/ring offsets, dependency callback storage, watchdog state, error-capture fields, and GuC priority bookkeeping. It also defines `struct i915_capture_list`, `enum i915_request_state`, request fence flags such as `I915_FENCE_FLAG_ACTIVE`, `PQUEUE`, `HOLD`, `BOOST`, and `COMPOSITE`, and APIs for create, await, commit, queue, submit, unsubmit, cancel, wait, retire, show, and module lifecycle.

## Control flow
The header’s inline helpers classify request progress from fence flags, software-fence state, and hardware status page seqnos. Consumers create a request, add dependencies, commit it, queue it, wait or inspect it, and finally allow retirement/freeing through reference-counted fence release.

## Dependencies
It includes Linux `dma-fence`, hrtimer, irq work, lockdep, i915 GEM/context/engine/timeline types, scheduler, selftest, software fence, VMA resource, and UAPI DRM definitions.

## Integration points
Engine backends, execbuf, scheduler code, breadcrumbs, object synchronization, debug printers, selftests, and tracepoints all use these definitions.

## Risks
The struct has explicit warnings about lockless RCU lookup racing with slab reuse. Fields must be initialized deliberately; changing layout or flags can break request lifetime, completion detection, and submission ordering.

## Test/build signals
Build catches API signature mismatches across i915. Runtime/selftest signals include request state transitions, wait semantics, timeline order checks, and enabled `CONFIG_DRM_I915_SELFTEST` request tests.

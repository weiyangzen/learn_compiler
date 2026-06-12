# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_ring_submission.c

## Purpose
`intel_ring_submission.c` implements legacy i915 ringbuffer submission for pre-execlists platforms. It wires engine operations, ring setup, status-page setup, request allocation, context switching, reset handling, IRQ handling, and engine-class-specific command emitters for render, video, blitter, and VEBox engines.

## Important APIs/data structures
- `intel_ring_submission_setup()` is the public setup entry. It installs engine callbacks, creates the legacy timeline, creates and pins the shared ring, optionally creates the Gen7 residual-clear workaround batch, and transfers cleanup responsibility to `engine->release`.
- `xcs_resume()`, `xcs_sanitize()`, `reset_prepare()`, `reset_rewind()`, `reset_cancel()`, and `reset_finish()` implement resume and reset behavior.
- `ring_context_ops` supplies legacy context allocation, pre-pin, reset, revoke, cancel, and destroy hooks.
- `ring_request_alloc()` emits the per-request invalidate/context-switch preamble before user payload emission.
- `i9xx_submit_request()` and `gen6_bsd_submit_request()` publish the request tail, with a special Gen6 BSD wake sequence.

## Control flow
Setup starts with `setup_common()`, then dispatches by `engine->class` through `setup_rcs()`, `setup_vcs()`, `setup_bcs()`, or `setup_vecs()`. It creates a timeline from the engine status page, creates a 16 KiB ring, locks the involved GEM objects with ww retry handling, pins the timeline and ring, initializes any Gen7 clear-residual context-switch batch, then sets `engine->release`.

On resume, `xcs_resume()` stops and clears the ring, configures the status page using physical or GGTT addressing, resets breadcrumbs, programs `RING_START`, validates cached head/tail, updates available space, configures Gen6 PPGTT if present, reprograms `RING_HEAD` and `RING_TAIL`, enables `RING_CTL`, clears `STOP_RING`, and finally writes a non-empty tail if queued work exists.

Request allocation reserves extra legacy preamble space, emits cache/TLB invalidation, switches address space via `switch_mm()`, optionally clears residual state via a workaround batch, emits `MI_SET_CONTEXT` for stateful render contexts, remaps Gen7 L3 slices, and then releases the extra reservation. Submission calls `i915_request_submit()`, issues a write memory barrier, and writes `RING_TAIL`.

Reset handling stops the command streamer, rewinds the legacy ring head to the first incomplete request or the ring tail, marks submitted requests as skipped on cancel, and signals breadcrumbs. IRQ handling is minimal: user interrupts signal breadcrumbs.

## Dependencies
The implementation depends on GEM internal object allocation, `gen2_engine_cs.h`, `gen6_engine_cs.h`, `gen6_ppgtt.h`, `gen7_renderclear.h`, request/context/timeline/ring APIs, GT IRQ and reset helpers, uncore MMIO accessors, mitigation flags, and status-page/breadcrumb infrastructure. It uses many platform macros such as `GRAPHICS_VER`, `IS_HASWELL`, `HAS_L3_DPF`, and engine class/id constants.

## Integration points
This file is the legacy submission backend for `struct intel_engine_cs`. It installs `engine->submit_request`, `engine->request_alloc`, `engine->cops`, IRQ callbacks, reset callbacks, emit functions, and release cleanup. It integrates with `intel_timeline_create_from_engine()` for HWSP sequence storage, `intel_engine_create_ring()` for the global ring, Gen6 PPGTT page-directory programming, Gen7 render-clear mitigation, and breadcrumb signaling.

## Risks
Hardware ordering is fragile: status page writes, `RING_HEAD`, `RING_TAIL`, `RING_CTL`, and PPGTT programming use posting reads, forcewake, waits, and workarounds. Context-switch preambles must reserve the exact number of dwords or `intel_ring_advance()` will assert. Reset rewind deliberately skips guilty requests but may continue later requests on corrupted logical context state. Gen6 BSD tail updates require a special wake sequence, and Gen7 residual clearing must track `wa_ctx.vma->private` correctly to avoid stale context references.

## Test/build signals
The file conditionally includes `selftest_ring_submission.c` under `CONFIG_DRM_I915_SELFTEST`. Build coverage also exercises many generation-specific emit helpers through callback assignment. Runtime diagnostics include `ENGINE_TRACE`, `gt_err`, `drm_err`, `drm_warn`, `GEM_BUG_ON`, and register wait timeouts around resume, reset, TLB flush, and BSD wake paths.

# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_submission.c

## Purpose

This file implements the i915 GuC command submission backend. It replaces direct execlists-style submission with a GuC-mediated scheduler path: contexts are assigned GuC ids, registered with firmware, scheduled through H2G actions, and completed or reset through G2H notifications. It also wires GuC submission into engine vfuncs, virtual engines, multi-LRC parallel contexts, engine busyness accounting, TLB invalidation, reset recovery, debug dumping, and selftest inclusion.

## Important APIs/Data Structures

The exported entry points include `intel_guc_submission_init_early`, `intel_guc_submission_init`, `intel_guc_submission_setup`, `intel_guc_submission_enable`, `intel_guc_submission_disable`, `intel_guc_submission_fini`, reset/cancel helpers, G2H message processors, TLB invalidation helpers, busyness park/unpark helpers, active request dumping, and context info printers.

Core state lives in `struct intel_guc`: `context_lookup` maps GuC context ids to `struct intel_context`; `submission_state` tracks id allocation, destroyed contexts, workers, thresholds, and reset failure masks; `timestamp` stores GuC engine usage sampling state; `sched_engine` is the shared software scheduler used by this backend. Per-context state lives under `ce->guc_state`, including `sched_state` bits, blocked fences, request lists, priority counters, and delayed schedule-disable work.

Important internal structures include `struct guc_virtual_engine`, `struct parent_scratch`, `struct context_policy`, and `struct scheduling_policy`. The scheduler state bitset models registered/enabled/pending-disable/pending-enable/banned/destroyed/blocked/closed/wait-for-deregister conditions.

## Control Flow

Early init initializes xarrays, locks, lists, work items, timestamp work, GuC id limits, and feature-selection flags. Init allocates descriptor pools for older GuC submission ABI, TLB wait lookup state, and the bitmap used for contiguous multi-LRC id ranges. Engine setup creates or shares a GuC `i915_sched_engine`, replaces engine context ops and request hooks, initializes breadcrumbs and IRQ handlers, and installs GuC-specific sanitize/release paths.

Request allocation performs cache/TLB invalidation, initializes GuC context state, cancels delayed schedule-disable work, pins or assigns a GuC id, registers the context if needed, and fences the request if a prior disable or deregister G2H is still outstanding. Submission either bypasses the tasklet when state is ready or queues requests by priority. The tasklet coalesces requests for one scheduling context, registers missing contexts, moves LRC tails or appends multi-LRC work queue items, and sends schedule/submit H2Gs.

Unpin and close paths delay or send schedule-disable H2Gs, with software fences preventing resubmission until the disable G2H arrives. Destruction deregisters contexts through a worker when firmware is available, or frees immediately when submission is disabled or the id is no longer mapped. Reset prepare disables submission, stops interrupts, flushes queues/workers, scrubs outstanding G2H state, and resets busyness accounting; reset and cancel paths replay or mark requests; reset finish restores global policies and re-enables the tasklet.

G2H handlers process context deregister completion, schedule enable/disable completion, context reset notifications, error capture events, engine reset failures, and TLB invalidation responses. Multi-LRC support builds parent/child virtual contexts and emits semaphore handshakes around batch starts and final breadcrumbs so preemption only occurs at safe points.

## Dependencies

The implementation depends on i915 GT, engine, LRC, request, breadcrumb, PM, reset, IRQ, ring, MOCS, and GPU command helpers; GuC ADS, capture, print, CT/send helpers; kernel xarray, ida, bitmap, tasklet, workqueue, waitqueue, irq_work, spinlock, hrtimer-adjacent timing, and runtime PM primitives. ABI constants come from GuC action and descriptor definitions included through the GuC headers.

## Integration Points

`intel_uc.c` calls the init/enable/disable/reset/suspend-related entry points when GuC submission is selected. Engine setup installs this backend into every engine that uses GuC submission. GuC CT message dispatch calls the G2H processors in this file. PM hooks call busyness park/unpark and runtime idle waits. Debugfs and error-state paths use the print/dump helpers. Selftests are included at the bottom when `CONFIG_DRM_I915_SELFTEST` is enabled.

## Risks

The highest-risk areas are lock ordering, lost G2H replies across reset, GuC id stealing, delayed schedule-disable races with close/execbuf, multi-LRC work queue wrapping, GT/runtime PM lifetime, and TLB invalidation waits in reclaim-sensitive paths. The file encodes many `GEM_BUG_ON` assumptions about context type, pinning, ABI version, and id mapping, so small ordering changes can turn into hangs, wedge paths, or use-after-free bugs.

## Test/Build Signals

Build coverage requires i915 DRM, GuC firmware ABI headers, and architecture support for the referenced GT registers. Runtime signals include GuC submission enable logs, G2H protocol errors, reset-finish outstanding-response warnings, TLB invalidation timeout logs, debugfs submission/context dumps, PM busyness counter sanity, and i915 selftests from `selftest_guc.c`, `selftest_guc_multi_lrc.c`, and `selftest_guc_hangcheck.c`.

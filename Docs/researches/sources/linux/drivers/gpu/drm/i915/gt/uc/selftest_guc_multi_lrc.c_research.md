# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/selftest_guc_multi_lrc.c

## Purpose
`selftest_guc_multi_lrc.c` validates basic GuC submission of parallel logical ring contexts. It creates a parent context with multiple child contexts in a selected engine class and submits no-op requests across that parallel set.

## Important APIs and Data Structures
The exported entry point is `intel_guc_multi_lrc_live_selftests()`. Internal helpers include `logical_sort()`, `multi_lrc_create_parent()`, `multi_lrc_context_unpin()`, `multi_lrc_context_put()`, `multi_lrc_nop_request()`, `__intel_guc_multi_lrc_basic()`, and `intel_guc_multi_lrc_basic()`. It uses `struct intel_context`, child context iteration, `intel_engine_create_parallel()`, `struct i915_request`, and fence flag `I915_FENCE_FLAG_SUBMIT_PARALLEL`.

## Control Flow
The test iterates engine classes, skipping compute and render classes because breadcrumb handshaking is unsupported there. For each eligible class with more than one engine, it sorts siblings by logical mask, creates a parallel parent context, emits a parent request and child requests, marks the last child as parallel-submit, waits for completion, waits for GT idle, then unpins and drops the parent.

## Dependencies
The file depends on GuC submission, engine enumeration, parallel context creation, request submission, scheduler wait helpers, and GT idle waiting. It includes spinner/reset/heartbeat/mock context headers, though the active path primarily uses request and scheduler helpers.

## Integration Points
This is a live selftest gated by `intel_uc_uses_guc_submission()`. It exercises the same parallel context structures used by multi-LRC users and validates that GuC handles a minimal parallel request fanout.

## Risks
The helper returns `ERR_PTR(0)` when not enough engines are available, which the caller treats specially by interpreting the pointer value as null after `IS_ERR()` behavior; this is subtle. Incorrect logical sorting would submit children in the wrong engine order. Cleanup assumes parent contexts own child creation references.

## Test and Build Signals
Runtime pass criteria are successful parent creation, request creation, request completion, and GT idle for all eligible classes. The entry point skips on wedged GTs or when GuC submission is inactive.

# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/i915_gem_context.c

## Purpose
This live selftest file stresses GEM context behavior: context switching, parallel context submission, execution against real and fake huge objects, shared contexts, SSEU/RPCS programming, read-only objects, and VM isolation through per-context address spaces and scratch pages.

## Important APIs/Data Structures
Important helpers include `live_nop_switch()`, `live_parallel_switch()`, `gpu_fill()`, `cpu_fill()`, `file_add_object()`, `throttle()`, `igt_ctx_exec()`, `igt_shared_ctx_exec()`, `rpcs_query_batch()`, `igt_ctx_sseu()`, `igt_ctx_readonly()`, `write_to_scratch()`, `read_from_scratch()`, `check_scratch_page()`, and `igt_vm_isolation()`. `struct parallel_switch` coordinates worker-thread context switching. The exported entry point is `i915_gem_context_live_selftests()`.

## Control Flow
The subtest table runs no-op switching first, then parallel switching, context execution, read-only validation, SSEU validation, shared-context execution, and VM isolation. The execution tests create contexts, select engines, fill objects by CPU or GPU, throttle outstanding requests, and verify completion. VM isolation creates separate contexts and objects, writes to scratch or object-backed addresses from one context, then confirms another context observes isolation rather than leaked mappings.

## Dependencies
The file depends on GEM context creation and registration, engine iteration, request allocation, batch emission, file-private object handles, huge object helpers, context SSEU state, PPGTT address spaces, scratch pages, and i915 selftest fixtures.

## Integration Points
It is a broad integration point between context lifetime management, engine scheduling, VM binding, object lookup tables, request throttling, and user-visible context state. It also uses low-level batch commands to query or modify state across engines.

## Risks
The tests are sensitive to engine capability, preemption/scheduling behavior, PPGTT correctness, and context persistence/no-error-capture flags. Parallel workers can expose races in context pinning and switching. SSEU checks are platform-specific and may skip or fail depending on hardware capabilities.

## Test/Build Signals
Build signals require context, request, VM, and engine APIs. Runtime pass signals are all seven live subtests returning zero, no request errors during throttle/release, no read-only write success, correct RPCS/SSEU observations, and scratch-page isolation preserving per-context address-space boundaries.

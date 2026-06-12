# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_ring_submission.c

## Purpose
This file tests legacy ring-submission context-switch workaround batch behavior. It replaces the engine workaround batch with a custom marker batch and verifies it runs only on expected user-context transitions.

## Important APIs/data structures
- `intel_ring_submission_live_selftests()` is the exported entry point.
- `create_wally()` creates a pinned GGTT batch that writes `STACK_MAGIC` into its own result slot.
- `context_sync()`, `new_context_sync()`, `mixed_contexts_sync()`, `double_context_sync_00()`, and `kernel_context_sync_00()` exercise context transitions.
- `engine->wa_ctx.vma` is temporarily swapped with the custom workaround batch.

## Control flow
The entry point runs only for `INTEL_SUBMISSION_RING`. For each capable engine, `live_ctx_switch_wa()` saves and clears the current WA batch pointer, installs the custom batch, and runs checks. Mixed-context checks expect no WA marker for kernel context, but require the marker after kernel-to-user and user-to-user transitions. Same-context and user-kernel-user checks expect the marker not to be re-emitted unnecessarily. The original WA batch is restored afterward.

## Dependencies
- i915 selftest framework, legacy ring submission, engine PM, GEM internal objects/VMAs, context creation, and request waiting.
- Uses `MI_STORE_DWORD_IMM` encodings that vary by graphics generation.

## Integration points
- Verifies legacy ring-submission engine workaround behavior visible during context switches.
- Integrates with `engine->wa_ctx` state, so it directly tests the same field used by production submission code.

## Risks
- The test temporarily overwrites `engine->wa_ctx.vma`; failure to restore would affect subsequent submissions.
- Gen4/Gen5 are skipped because `MI_STORE_DWORD` privilege rules make the marker batch unsuitable.
- Context-switch expectations are specific to legacy ring submission and should not run on execlists/GuC paths.

## Test/build signals
- Build signal: requires legacy ring submission and selftest helpers.
- Runtime success means `STACK_MAGIC` appears exactly where expected, request waits complete, and `igt_flush_test()` passes after each engine.

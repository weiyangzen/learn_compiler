# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_hangcheck.c

## Purpose
This file implements live i915 GT hangcheck and reset selftests. It deliberately creates hanging GPU requests, resets engines or the whole GT under many conditions, and verifies that request completion, error propagation, reset accounting, eviction waiters, and error handling recover without wedging the device.

## Important APIs/data structures
- `intel_hangcheck_live_selftests()` is the exported live-test entry point.
- `struct hang` owns a kernel context, a hardware-status object, and a looping batch object used to create controlled hangs.
- `hang_init()`, `hang_create_request()`, `wait_until_running()`, and `hang_fini()` are the core hang construction and cleanup helpers.
- Reset tests use `intel_gt_reset()`, `intel_engine_reset()`, `__intel_engine_reset_bh()`, `intel_gt_handle_error()`, `i915_reset_count()`, and `i915_reset_engine_count()`.
- `struct active_engine`, kthread workers, `igt_spinner`, and `intel_selftest_saved_policy` provide concurrent load and scheduler/reset-policy control.

## Control flow
`intel_hangcheck_live_selftests()` skips unsupported or already wedged GTs, takes a runtime-PM wakeref, and runs a table of subtests through `intel_gt_live_subtests()`. Early tests validate that the synthetic hanging batch can run and that global and engine resets can occur around no-op requests. Active reset tests create a request that writes its seqno to the HWS and then loops forever, wait until the seqno is visible, trigger reset, and verify the guilty request is completed with the expected error.

The broader reset suite exercises idle and active engine resets, forced reset-timeout failures, concurrent activity on other engines, priority/self-reset cases, atomic reset paths, queued-reset replay, waits on stuck requests, and error-capture handling. Eviction tests pin active VMAs or fence registers behind a hanging request, start an eviction thread that blocks on the request, then reset the GPU and ensure the waiter completes.

## Dependencies
- i915 GT reset, engine PM, heartbeat, scheduler policy, GEM context/object/VMA, eviction, request, and error-capture code.
- Selftest helpers: `igt_reset`, `igt_atomic`, `igt_spinner`, `igt_flush_test`, `i915_random`, mock DRM/context utilities, and scheduler helper routines.
- Kernel kthreads, work items, completion objects, wait loops, and runtime PM.

## Integration points
- Validates the reset machinery that hangcheck, heartbeat, and error handling rely on during real GPU hangs.
- Couples to engine submission backends via request creation, batch emission, heartbeat suppression, and GuC-specific reset behavior branches.
- Exercises VM eviction/fence paths because reset must unblock memory-management waiters that are waiting on hung GPU fences.

## Risks
- The file intentionally perturbs reset flags, disables heartbeats, and creates infinite batches; missed cleanup can leave a wedged GT or stale reset state.
- GuC submission changes reset accounting and who initiates engine resets, so several paths need backend-specific expectations.
- Atomic reset tests disable tasklets and bottom halves; ordering bugs can deadlock or mask scheduler failures.
- The synthetic batches depend on generation-specific MI command encoding and store-dword support.

## Test/build signals
- Build signal: requires `CONFIG_DRM_I915_SELFTEST` paths and successful compilation against i915 GT reset and selftest helper APIs.
- Runtime success is no nonzero return from `intel_hangcheck_live_selftests()` and no final `intel_gt_is_wedged()` state.
- Log signals include reset counts matching expectations, requests completing after reset, no unexpected global reset during engine-reset tests, and clean `igt_flush_test()` results after each disruptive phase.

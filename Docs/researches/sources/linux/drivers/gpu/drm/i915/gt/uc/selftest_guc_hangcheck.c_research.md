# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/selftest_guc_hangcheck.c

## Purpose
`selftest_guc_hangcheck.c` verifies that a GuC reset while work is spinning causes heartbeat hangcheck and GPU reset accounting to behave correctly, and that the engine can submit work afterward.

## Important APIs and Data Structures
The exported entry point is `intel_guc_hang_check()`. Internal helpers are `nop_request()` and the subtest `intel_hang_guc()`. The test uses `struct intel_gt`, `struct intel_engine_cs`, `struct i915_gpu_error`, `struct intel_context`, `struct igt_spinner`, request objects, heartbeat properties, `GUC_STATUS`, and reset count helpers.

## Control Flow
The test creates a kernel context and runtime PM wakeref, creates a spinner request on any engine, lowers heartbeat interval to `BEAT_INTERVAL`, submits the spinner, calls `intel_reset_guc()`, and confirms `GS_MIA_IN_RESET` is set. It then waits for the request to complete through hangcheck/reset handling, verifies reset count changed, restores heartbeat, and submits a no-op request to prove the engine recovered.

## Dependencies
The file depends on GuC submission, GT reset support, engine heartbeat controls, request/spinner selftest helpers, runtime PM, and uncore register reads. It includes reset and scheduler selftest headers and mock context support.

## Integration Points
`intel_guc_hang_check()` is a live selftest registered through `intel_gt_live_subtests()`. It integrates with the engine heartbeat subsystem, GuC reset path, global GPU reset accounting, and request completion infrastructure.

## Risks
The test intentionally triggers a reset path and is timing-sensitive. Failure to restore the old heartbeat interval would perturb later tests. If `intel_reset_guc()` behavior or `GUC_STATUS` semantics change, the status assertion may become stale.

## Test and Build Signals
Runtime success requires the spinner request to complete after reset, reset count to increment, and a follow-up no-op request to complete. The entry point skips cleanly on wedged GTs or when GuC submission is disabled.

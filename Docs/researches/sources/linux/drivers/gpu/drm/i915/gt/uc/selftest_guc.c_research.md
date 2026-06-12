# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/selftest_guc.c

## Purpose
`selftest_guc.c` contains GuC live selftests for submission recovery, GuC ID exhaustion/stealing, and fast asynchronous H2G error handling. These tests exercise GuC submission behavior under conditions that are hard to validate with normal rendering workloads.

## Important APIs and Data Structures
The exported entry point is `intel_guc_live_selftests()`. Test helpers include `request_add_spin()`, `nop_user_request()`, `bad_h2g()`, and subtests `intel_guc_scrub_ctbs()`, `intel_guc_steal_guc_ids()`, and `intel_guc_fast_request()`. The code uses `struct intel_gt`, `struct intel_guc`, `struct intel_context`, `struct i915_request`, `struct igt_spinner`, and GuC fields such as `submission_state.num_guc_ids`, `number_guc_id_stolen`, and `fast_response_selftest`.

## Control Flow
The live selftest entry exits early if the GT is wedged or GuC submission is not active. CTB scrubbing creates contexts whose GuC G2H messages are intentionally dropped, waits for requests, forces retire/error handling, then confirms the GT idles. GuC ID stealing reduces the available ID pool, blocks submissions behind a spinner until allocation returns `-EAGAIN`, releases work, submits again, and verifies the steal counter increased. The fast request test keeps a spinner alive, sends an invalid async schedule H2G command, waits for the expected error-response marker, and confirms the spinner did not die.

## Dependencies
The file depends on live GT selftest infrastructure, request creation, scheduler helpers, runtime PM, GuC send paths, and spinner support. It includes `gt/intel_gt_print.h`, `intel_guc_print.h`, `selftests/igt_spinner.h`, and `selftests/intel_scheduler_helpers.h`.

## Integration Points
The tests are registered through `intel_gt_live_subtests()` and run only on a real initialized GT using GuC submission. They interact with GuC CTB, request scheduling, GT reset/error handling, and context registration/deregistration paths.

## Risks
These tests deliberately mutate GuC submission internals and inject missing G2H messages, so cleanup must always restore runtime PM, context refs, spinner state, and `num_guc_ids`. Timing-sensitive waits can fail on slow or unhealthy hardware. The fast response test relies on a magic selftest counter value being updated by GuC response handling elsewhere.

## Test and Build Signals
Build coverage comes from selftest compilation with i915 internals. Runtime pass signals are completion of all subtests without request timeouts, GT idle failures, missing steal counter increments, or unexpected fast-response state.

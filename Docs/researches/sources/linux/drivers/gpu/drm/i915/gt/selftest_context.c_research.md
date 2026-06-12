# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_context.c

## Purpose
Live selftests for intel context sizing, active-context lifetime, idle barriers, and remote context activity handling on i915 GT engines.

## Important APIs/Data Structures
- `intel_context_live_selftests()`: registers the file's live subtests.
- `request_sync()` and `context_sync()`: local synchronization helpers for request completion and context active/barrier retirement.
- `live_context_size()`: verifies hardware does not write past the advertised context image size.
- `live_active_context()`: verifies contexts remain active until idle barriers or equivalent mechanisms complete.
- `live_remote_context()`: verifies remote context request preparation does not break active tracking.

## Control Flow
Each live test iterates engines from the target GT. `live_context_size()` temporarily increases the engine context size by one page, poisons the added red zone, submits a context request and kernel request to force context save/switch, then checks that the red zone remains intact.

`live_active_context()` disables heartbeat for the engine, repeatedly submits requests on a context, confirms the context active object remains non-idle until idle barriers flush, then waits for engine PM to park. GuC submission skips this test because it uses a different unpin notification path.

`live_remote_context()` creates local and remote contexts, prepares remote requests from local and kernel contexts, and verifies the remote active object is not prematurely idle after foreign fences are inserted.

## Dependencies
- `i915_selftest.h`, GT and engine PM APIs, heartbeat configuration, intel context/request/timeline APIs.
- Mock context and DRM helpers for selftest support.
- `igt_flush_test()` to verify no lingering GPU work after each engine.

## Integration Points
- Invoked through the i915 live selftest framework using `intel_gt_live_subtests()`.
- Exercises production context creation, request submission, timeline locking, active object barriers, and PM wakeref paths.
- Interacts with engine heartbeat settings to avoid unrelated heartbeat work changing test conditions.

## Risks
- Timing-sensitive waits can fail on slow or wedged hardware.
- The tests mutate `engine->context_size`, `engine->default_state`, and heartbeat interval temporarily; cleanup ordering is critical.
- GuC and execlists have different context lifetime mechanisms, so assumptions must remain submission-backend-aware.

## Test/Build Signals
- Successful build requires context, engine PM, and active-object APIs to match expected signatures.
- Runtime failures report red-zone overwrite, missing idle barrier, engine still awake, or remote context active-state errors.
- `igt_flush_test()` failures indicate the test left GPU work or errors behind.

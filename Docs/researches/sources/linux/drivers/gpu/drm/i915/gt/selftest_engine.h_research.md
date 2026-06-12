# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_engine.h

## Purpose
Header for GT-scoped engine selftest suite declarations shared by the engine selftest dispatcher and implementation files.

## Important APIs/Data Structures
- Forward declaration of `struct intel_gt`.
- `live_engine_pm_selftests(struct intel_gt *gt)`: engine PM live selftest suite entry.

## Control Flow
No runtime control flow exists in this header. It provides a compile-time contract used by `selftest_engine.c` to call the PM suite.

## Dependencies
- Minimal dependency surface: only the forward-declared GT type is needed.

## Integration Points
- Included by `selftest_engine.c` and `selftest_engine_pm.c`.
- Serves as the local registry boundary for engine selftest suites.

## Risks
- Prototype drift breaks the dispatcher or hides missing coverage at compile time.
- Adding declarations here without wiring them into the dispatcher does not make a suite run.

## Test/Build Signals
- Compile errors are the main signal for this header.
- Runtime coverage is visible only through callers that register declared suites.

# Research: sources/linux/drivers/gpu/drm/i915/gt/mock_engine.h

## Purpose
Declares the mock i915 engine type and public helpers used by selftests to create, initialize, flush, reset, and free software-backed engines.

## Important APIs/Data Structures
- `struct mock_engine`: embeds `struct intel_engine_cs` and adds fake hardware queue state: `hw_lock`, `hw_queue`, and `hw_delay`.
- `mock_engine()`: constructor for a named mock engine ID.
- `mock_engine_init()`: second-stage initialization for scheduler, PM, breadcrumbs, and kernel context.
- `mock_engine_flush()`, `mock_engine_reset()`, `mock_engine_free()`: lifecycle and control helpers.

## Control Flow
The header only declares interfaces. Typical use is constructor, init, request execution through standard engine callbacks, optional flush/reset in tests, and final free through engine cleanup.

## Dependencies
- Includes Linux list, spinlock, and timer types because they are embedded in `struct mock_engine`.
- Includes `gt/intel_engine.h` for the embedded production engine object.

## Integration Points
- Mock tests include this header to obtain an `intel_engine_cs` compatible object.
- The embedded base field allows container conversion between generic engine code and mock-specific queue state.

## Risks
- Because the mock type embeds production engine state, structure lifetime must follow engine release rules.
- Public control helpers can complete or cancel requests abruptly, so tests must hold references correctly.

## Test/Build Signals
- Prototype drift produces compile failures in mock selftests.
- Runtime signals include leaked requests, stuck fake queues, or timer warnings during mock engine teardown.

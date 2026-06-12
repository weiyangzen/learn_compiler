# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_engine_heartbeat.h

## Purpose
Declares heartbeat control helpers used by i915 GT selftests to temporarily disable and restore engine heartbeat behavior.

## Important APIs/Data Structures
- Forward declaration of `struct intel_engine_cs`.
- `st_engine_heartbeat_disable()` / `st_engine_heartbeat_enable()`: PM-holding helper pair.
- `st_engine_heartbeat_disable_no_pm()` / `st_engine_heartbeat_enable_no_pm()`: helper pair for tests that must not make engines appear active.

## Control Flow
The header has no runtime flow. Callers use disable/enable pairs around test regions that deliberately block or manipulate engine scheduling.

## Dependencies
- No heavy includes; only the engine type is forward-declared.
- Implemented by `selftest_engine_heartbeat.c`.

## Integration Points
- Included by heartbeat, PM, and execlists selftests.
- Provides a common way for tests to avoid heartbeat interference while preserving default heartbeat settings afterward.

## Risks
- Mispaired disable/enable calls can leave heartbeat off or restore it too early.
- Choosing the PM-holding variant in an idle-sensitive test can invalidate PM assertions.

## Test/Build Signals
- Compile failures catch prototype drift.
- Runtime issues appear as hanging tests, unexpected PM-awake state, or heartbeat work remaining disabled after a test.

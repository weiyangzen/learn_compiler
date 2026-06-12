# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_context_param.h

## Purpose
This small header provides a context-parameter setter for the per-context watchdog timeout.

## Important APIs/Data Structures
- `intel_context_set_watchdog_us(struct intel_context *ce, u64 timeout_us)` stores a timeout in `ce->watchdog.timeout_us`.
- It depends on the `watchdog` substructure in `struct intel_context`.

## Control Flow
The inline function directly assigns the requested microsecond timeout. It does not validate ranges, take locks, or communicate with hardware by itself.

## Dependencies
- Includes Linux types and `intel_context.h`.
- Uses `u64` timeout units in microseconds.

## Integration Points
- Intended for code translating user or driver policy into context-level watchdog configuration.
- The actual enforcement or submission-time use of the timeout is outside this file.

## Risks
- Lack of validation means callers must clamp or reject unsupported values before calling.
- The setter has no locking, so callers must ensure appropriate serialization if the field can race with consumers.

## Test/Build Signals
- Compile-only validation covers the inline helper.
- Behavior is visible only through downstream watchdog consumers and scheduling tests.

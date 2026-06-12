# Research: sources/linux/drivers/gpu/drm/i915/gt/selftests/mock_timeline.h

## Purpose
This header exposes the mock timeline lifecycle used by i915 GT selftests.

## Important APIs/Data Structures
It forward declares `struct intel_timeline` and declares `mock_timeline_init(struct intel_timeline *timeline, u64 context)` and `mock_timeline_fini(struct intel_timeline *timeline)`.

## Control Flow
There is no executable control flow in the header; it defines the interface that selftest C files call before and after using a stack or allocated mock timeline.

## Dependencies
It depends only on the `intel_timeline` type declaration and the `u64` type being available from including contexts.

## Integration Points
The header links mock timeline users to `mock_timeline.c`. It is scoped under `selftests`, so it is intended for test-only code rather than production submission paths.

## Risks
Consumers must pair init and fini and must not assume this mock has full real-timeline behavior. Missing full type inclusion is acceptable only where callers include the real timeline headers separately.

## Test/Build Signals
Build success confirms the prototypes match the implementation and caller expectations. Runtime validation is delegated to `mock_timeline_fini()`.

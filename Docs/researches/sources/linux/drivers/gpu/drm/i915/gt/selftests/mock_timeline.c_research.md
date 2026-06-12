# Research: sources/linux/drivers/gpu/drm/i915/gt/selftests/mock_timeline.c

## Purpose
This file provides a minimal mock `intel_timeline` implementation for tests that need timeline state without constructing a full engine-backed runtime.

## Important APIs/Data Structures
`mock_timeline_init()` initializes the embedded mutex, pins the timeline, creates the request list, sets the timeline context id, and initializes the `hwsp_seqno` pointer to `intel_timeline.hwsp_seqno`. `mock_timeline_fini()` asserts that request storage is empty before teardown.

## Control Flow
Initialization is direct field setup: lock class, pin count, list head, context value, and HWSP pointer. Finalization performs only a `GEM_BUG_ON()` guard against leaked requests.

## Dependencies
It includes `intel_timeline.h`, `intel_timeline_types.h`, and its local header. It relies on Linux mutex/list primitives and i915 `GEM_BUG_ON()`.

## Integration Points
Mock timelines are used by selftests that instantiate timeline consumers without a full GPU submission path. The caller owns allocation and lifetime; this file only initializes and checks the object.

## Risks
Because the mock bypasses normal timeline construction, tests using it can miss behavior tied to real HWSP allocation, retirement, or synchronization. The finalizer catches leaked requests but does not free additional resources.

## Test/Build Signals
The build signal is symbol availability for selftest code. Runtime signal is absence of the `GEM_BUG_ON()` in `mock_timeline_fini()`.

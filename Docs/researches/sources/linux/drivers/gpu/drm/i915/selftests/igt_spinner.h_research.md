# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_spinner.h

## Purpose
Declares the reusable i915 selftest GPU spinner object and APIs.

## Important APIs/Data Structures
- `struct igt_spinner`: GT pointer, HWS object, batch object, pinned VMAs, context, batch mapping, and sequence mapping.
- Public functions for init, pin, request creation, end, fini, and wait.

## Control Flow
The header defines the lifecycle expected by callers: initialize, optionally pin, create a spinning request, wait for it to start, end the spinner, and finish cleanup.

## Dependencies
Includes GEM context, engine, driver, request, and selftest headers because callers need concrete context/request types.

## Integration Points
Consumed by live request and scheduler tests that need controlled active GPU work.

## Risks
Lifecycle misuse can leak pinned VMAs or leave a request spinning. The API binds one spinner to one context once pinned.

## Test/Build Signals
Compile failures expose signature or type drift. Runtime failures are reported by the implementation or spinner consumers.

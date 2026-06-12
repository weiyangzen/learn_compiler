# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_utils.h

## Purpose
`intel_display_utils.h` provides small display-wide utility macros and declarations. It centralizes common helpers that are not tied to one display subsystem.

## Important APIs/data structures
The header declares `intel_display_run_as_guest()` and `intel_display_vtd_active()`. It defines `MISSING_CASE(x)` for switch-default diagnostics, `fetch_and_zero(ptr)` for atomically-in-source-pattern fetching and clearing a variable, and frequency conversion macros `KHz(x)` and `MHz(x)`.

## Control flow
The function declarations have no header-local flow. `MISSING_CASE()` expands to a `WARN()` call. `fetch_and_zero()` expands to a GNU statement expression that saves `*ptr`, zeroes `*ptr`, and returns the saved value. The frequency macros are pure arithmetic expansions.

## Dependencies
The header depends on `linux/bug.h` for `WARN()` and `linux/types.h`. It forward-declares `struct intel_display`.

## Integration points
`fetch_and_zero()` is used by reset cleanup to consume saved state exactly once. `MISSING_CASE()` can be used across display switch statements to report unexpected enum values. The virtualization and VT-d declarations are implemented in `intel_display_utils.c` and can be used by memory, framebuffer, or platform policy code.

## Risks
`fetch_and_zero()` is not an atomic CPU operation; it is a convenience macro and must only be used under appropriate synchronization or ownership. `MISSING_CASE()` warns but does not provide recovery. Frequency macros can overflow if called with large values because they use ordinary integer multiplication.

## Test/build signals
Compile-time signals include macro compatibility with callers and availability of `WARN()`. Runtime signals are warning output for missed switch cases and correct reset-state cleanup where `fetch_and_zero()` is used.

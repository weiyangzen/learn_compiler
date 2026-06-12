# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_rpm.h

## Purpose
`intel_display_rpm.h` declares the display runtime-PM wrapper API and provides a scoped helper for balanced wakeref acquisition. It hides the parent runtime PM backend from most display code.

## Important APIs/data structures
The public API includes normal wakeref calls (`intel_display_rpm_get()` and `intel_display_rpm_put()`), state/assert helpers (`intel_display_rpm_suspended()`, `assert_display_rpm_held()`, `intel_display_rpm_assert_block()`, `intel_display_rpm_assert_unblock()`), and special-case calls for display power internals (`intel_display_rpm_get_raw()`, `intel_display_rpm_put_raw()`, `intel_display_rpm_get_if_in_use()`, `intel_display_rpm_get_noresume()`, `intel_display_rpm_put_unchecked()`).

The key macro is `with_intel_display_rpm(display)`, backed by `__with_intel_display_rpm()`. It uses a single-iteration `for` loop and a unique `struct ref_tracker *` variable to acquire a wakeref for a lexical block and release it automatically at loop exit.

## Control flow
The header has no runtime implementation except macro expansion. `with_intel_display_rpm()` expands into a loop that calls get before entering the body and put after the body executes. The loop sets the wakeref variable to NULL after releasing so the body runs only once.

## Dependencies
The header depends on `linux/types.h` and forward declarations for `struct intel_display` and `struct ref_tracker`. Callers only need the opaque display pointer and do not need to include the parent interface directly.

## Integration points
This header is meant for display code requiring runtime PM protection around register access, AUX access, power domain transitions, or state reads. The scoped macro is an integration convenience for short critical sections.

## Risks
The scoped macro depends on normal C control-flow behavior; unusual jumps out of the block must still preserve cleanup semantics. Raw and noresume APIs can bypass normal runtime PM behavior and should remain restricted. Callers must not use a wakeref after it has been put.

## Test/build signals
Compile-time validation includes correct function prototypes and macro expansion in callers. Runtime validation is wakeref balance, successful suspend/resume, and absence of RPM assertion failures under display register access paths.

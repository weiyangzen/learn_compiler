# Research: sources/linux/drivers/gpu/drm/xe/xe_force_wake.h

## Purpose
`xe_force_wake.h` exposes the forcewake API, iteration helpers, assertions, and scoped cleanup classes used to keep GT power domains awake around MMIO access.

## Important APIs/data structures
It declares init/get/put/string APIs, `for_each_fw_domain_masked()`, `for_each_fw_domain()`, `xe_force_wake_ref()`, `xe_force_wake_assert_held()`, `xe_force_wake_ref_has_domain()`, `struct xe_force_wake_ref`, and scope helpers `CLASS(xe_force_wake, ...)`, `xe_with_force_wake()`, and `xe_force_wake_release_only`.

## Control flow
Inline control flow checks refs, asserts awake state, tests returned ref masks, constructs a scoped ref by calling `xe_force_wake_get()`, and releases it automatically with `xe_force_wake_put()` at scope exit.

## Dependencies
It includes Xe assertions and forcewake types. The scoped classes rely on kernel cleanup-class macros available in the build environment.

## Integration points
Callers use scoped forcewake for short register-access blocks and release-only wrappers when a helper returns an already-acquired ref. FDinfo and EU-stall code in this work item use these patterns.

## Risks
`xe_force_wake_assert_held()` is intentionally for a single domain, not combined masks or all-domains. Direct get/put users must handle all error paths; scoped helpers are safer when lifetimes match lexical scopes.

## Test/build signals
Build signals include cleanup-class macro support and correct type visibility. Runtime signals include lockdep/assert coverage and balanced refcounts after scoped blocks.

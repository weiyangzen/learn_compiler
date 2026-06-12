# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_test.h

## Purpose
This header provides conditional test-only helpers and private-test-state identification for Xe KUnit builds.

## Important APIs/Data Structures
When `CONFIG_DRM_XE_KUNIT_TEST` is enabled, it defines `enum xe_test_priv_id`, `struct xe_test_priv`, macros `XE_TEST_DECLARE(x)` and `XE_TEST_ONLY(x)`, and inline helper `xe_cur_kunit_priv(id)`. Outside KUnit builds, the macros compile away and `xe_cur_kunit_priv()` returns `NULL`.

## Control Flow
`xe_cur_kunit_priv()` checks for a current KUnit test, reads `kunit->priv`, and returns it only if the embedded ID matches the requested subclass.

## Dependencies
It depends on Linux types and conditionally on KUnit headers.

## Integration Points
Live test code uses this header to expose test-only state without affecting production builds. It is especially relevant for tests that need custom private data in `current->kunit->priv`.

## Risks
Callers must ensure `test->priv` points to a structure embedding `struct xe_test_priv`; otherwise the ID read can be invalid. Production fallback must not hide required runtime behavior.

## Test/Build Signals
Builds with and without `CONFIG_DRM_XE_KUNIT_TEST` should both compile, with test-only code eliminated in non-test builds.

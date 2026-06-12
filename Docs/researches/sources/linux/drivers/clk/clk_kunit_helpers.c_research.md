# Research: sources/linux/drivers/clk/clk_kunit_helpers.c

## Purpose
`clk_kunit_helpers.c` packages common clock framework setup and teardown patterns into KUnit-managed helpers. Its job is to let tests acquire, register, enable, and publish clocks/providers without hand-writing cleanup paths, reducing lifetime bugs in clock KUnit suites.

## Important APIs/data structures
- `KUNIT_DEFINE_ACTION_WRAPPER(...)` wrappers for `clk_disable_unprepare`, `clk_put`, `clk_hw_unregister`, and `of_clk_del_provider`. These convert clock cleanup operations into reusable KUnit deferred actions.
- `clk_prepare_enable_kunit()`: performs `clk_prepare_enable()` and registers automatic `clk_disable_unprepare()` cleanup.
- `clk_get_kunit()`, `of_clk_get_kunit()`, `clk_hw_get_clk_kunit()`: managed acquisition helpers that call the normal CCF getters and automatically schedule `clk_put()`.
- `clk_hw_get_clk_prepared_enabled_kunit()`: compound helper that acquires a consumer handle from `clk_hw` and immediately prepares/enables it with automatic rollback.
- `clk_hw_register_kunit()` and `of_clk_hw_register_kunit()`: managed wrappers around provider registration that auto-unregister `clk_hw`.
- `of_clk_add_hw_provider_kunit()`: managed wrapper around `of_clk_add_hw_provider()` that auto-removes the provider on test teardown.
- Internal helper `__clk_get_kunit()` centralizes the error-preserving pattern before action registration.

## Control flow
- Every public helper follows the same pattern: call the normal clock-framework API, bail out immediately on error, then attach a KUnit cleanup action with `kunit_add_action_or_reset()`.
- `kunit_add_action_or_reset()` is significant here because failed action registration triggers immediate rollback of the just-created resource, keeping tests from leaking half-initialized clock objects.
- `clk_hw_get_clk_prepared_enabled_kunit()` layers helpers in sequence: acquire managed `struct clk`, then prepare/enable it, and convert any enable failure into an `ERR_PTR`.
- Registration helpers keep provider and provider-DT-node teardown ordering explicit by using separate action wrappers for unregister and provider removal.

## Dependencies
- Public clock APIs from `linux/clk.h` and `linux/clk-provider.h`.
- KUnit resource management from `kunit/resource.h` and clock-specific test declarations from `kunit/clk.h`.
- Slab/error/kernel helper infrastructure for ordinary kernel error handling.

## Integration points
- Used by `sources/linux/drivers/clk/clk_test.c` to keep test bodies focused on assertions rather than manual cleanup.
- Intended for both clock providers and consumers under test, spanning registration, DT provider publication, handle acquisition, and enable-state management.
- Exports all helpers with `EXPORT_SYMBOL_GPL`, so other in-tree KUnit test modules can reuse the same patterns.

## Risks
- These helpers intentionally encode teardown order assumptions. If core clock APIs ever require different ordering, helper behavior could mask or introduce test-only bugs.
- `clk_hw_get_clk_prepared_enabled_kunit()` returns `ERR_PTR(ret)` on enable failure after the handle has already been KUnit-managed; callers must still treat the return as an error pointer rather than assuming cleanup responsibility.
- Because cleanup is deferred to KUnit, tests that depend on mid-test teardown still need to invoke raw APIs explicitly instead of these wrappers.

## Test/build signals
- This file is itself support code for KUnit rather than a test suite, but its coverage is indirect and broad because `clk_test.c` relies on these helpers across overlay setup, provider registration, handle acquisition, and enable sequencing.
- Successful linkage requires both KUnit and common clock support; the module metadata (`MODULE_LICENSE`, `MODULE_DESCRIPTION`) indicates it builds as reusable test support rather than production clock logic.

# Research: sources/linux/lib/kunit/hooks-impl.h

## Purpose
This internal header declares KUnit hook implementations and provides the helper that installs them into the global hook table.

## Important APIs and Data Structures
- `__kunit_fail_current_test_impl()` is the implementation hook for failing the current test from bug/assertion contexts.
- `__kunit_get_static_stub_address_impl()` resolves active static stubs for a test.
- `kunit_install_hooks()` assigns these implementations into `kunit_hooks`.
- The hook table type is declared in `<kunit/test-bug.h>`.

## Control Flow
The only executable logic is the inline `kunit_install_hooks()`, which writes function pointers into the global `kunit_hooks` table.

## Dependencies
The header depends on `<kunit/test-bug.h>` for hook table declarations and uses `__printf` annotations for format checking.

## Integration Points
KUnit initialization code calls `kunit_install_hooks()` so built-in hook storage from `hooks.c` points at the KUnit framework implementations. Static stubs and current-test failure reporting depend on this connection.

## Risks
If hooks are not installed, bug-context failure reporting and static stubbing through the hook table will not reach KUnit's implementation. The header only declares implementations; mismatches with the actual definitions would be caught at link time.

## Test/Build Signals
Build validation checks the prototypes against implementation definitions. Runtime signals include static stub tests in `kunit-example-test.c` and any current-test failure reporting that uses the hook table.

# Research: sources/linux/lib/kunit/executor.c

## Purpose
This file implements the KUnit executor: runtime parameters, suite filtering, suite merging, listing, execution, and optional post-test shutdown for built-in KUnit.

## Important APIs and Data Structures
- Parameters include `kunit.action`, `kunit.autorun`, `kunit.filter_glob`, `kunit.filter`, `kunit.filter_action`, and built-in `kunit_shutdown`.
- Accessors include `kunit_action()`, `kunit_autorun()`, `kunit_filter_glob()`, `kunit_filter()`, and `kunit_filter_action()`.
- `struct kunit_glob_filter` holds split suite and test globs.
- Core APIs include `kunit_filter_suites()`, `kunit_free_suite_set()`, `kunit_exec_run_tests()`, `kunit_exec_list_tests()`, `kunit_merge_suite_sets()`, and built-in `kunit_run_all_tests()`.
- It references linker-defined KUnit suite sections for normal and init suites.

## Control Flow
Filtering optionally parses a glob into suite and test components, parses comma-separated attribute filters, copies only matching suites/tests, and frees intermediate copies after each filter stage. Execution prints KTAP headers when autorun is active and invokes `__kunit_test_suites_init()`. Listing prints suite and test names, optionally with attributes. Built-in `kunit_run_all_tests()` merges init and normal suite sections, checks `kunit_enabled()`, applies filters, dispatches run/list/list_attr actions, frees allocated filter copies, and finally handles optional shutdown.

## Dependencies
The file depends on reboot helpers, KUnit test APIs, KUnit attributes, glob matching, module/core parameter APIs, and linker-provided KUnit suite section symbols.

## Integration Points
KUnit registration macros place suites into linker sections consumed here. `attributes.c` provides attribute filter parsing and printing. `executor_test.c` is included directly for built-in `CONFIG_KUNIT_TEST`, giving the tests access to static helpers.

## Risks
Filtering allocates copies of suite and test arrays; error paths must free partially built copies without freeing original linker-section suites. Attribute filtering mutates the filter string. `autorun=false` still initializes suites with the autorun flag passed through, so callers must understand manual-run behavior. Unknown `action` values log errors but do not run tests.

## Test/Build Signals
`executor_test.c` covers glob parsing, suite/test filtering, empty results, attribute filters, and skip action. Built-in execution emits KTAP headers and may power off, halt, or reboot when `kunit_shutdown` is set.

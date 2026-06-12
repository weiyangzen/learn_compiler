# Research: sources/linux/include/kunit/test.h

## Purpose
This is the central KUnit public API header. It defines test cases, suites, running test state, registration macros, parameterized tests, managed allocations, logging, skipping, and expectation/assertion macros.

## Important APIs/Data Structures
Key types are `enum kunit_status`, `enum kunit_speed`, `struct kunit_attributes`, `struct kunit_case`, `struct kunit_suite`, `struct kunit_suite_set`, `struct kunit_params`, and `struct kunit`. Registration macros include `KUNIT_CASE*`, `kunit_test_suites()`, and init-section variants. Runtime APIs include `kunit_run_tests()`, suite filtering/execution helpers, `kunit_kmalloc*()`, `kunit_kfree()`, `kunit_vm_mmap()`, `kunit_cleanup()`, and assertion families `KUNIT_EXPECT_*` and `KUNIT_ASSERT_*`.

## Control Flow
Suites register by placing arrays in dedicated ELF sections. The executor initializes a `struct kunit`, runs suite/case init hooks, executes cases, records status/log output, and releases resources. Expectations mark failure and continue. Assertions call the shared failed-assertion path and abort through `kunit_try_catch`.

## Dependencies
It depends on KUnit assert/try-catch internals plus kernel modules, sections, static keys, lists, locks, allocation, string, and error helpers.

## Integration Points
Test modules include this header directly. KUnit resource APIs are included at the end for legacy convenience. Debugfs/logging, module loading, boot-time builtins, and parameter generators all meet here.

## Risks
Macros evaluate typed temporaries but still require expressions safe for evaluation. Assertion abort paths require cleanup hooks to tolerate partially initialized state. Suite arrays must be null-terminated, and parameter description buffers must respect `KUNIT_PARAM_DESC_SIZE`.

## Test/Build Signals
Build signals include section placement, macro type safety, and config-gated built-in behavior. Runtime signals include TAP output, debugfs logs, suite filtering, parameter counts, skipped comments, and failure/abort semantics.

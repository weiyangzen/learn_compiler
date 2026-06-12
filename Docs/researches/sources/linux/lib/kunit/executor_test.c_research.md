# Research: sources/linux/lib/kunit/executor_test.c

## Purpose
This file is a KUnit self-test suite for the executor filtering logic in `executor.c`.

## Important APIs and Data Structures
- The suite name is `kunit_executor_test`.
- Tests cover glob parsing, suite filtering, suite+test glob filtering, empty filter results, attribute filter parsing, attribute filtering, empty attribute results, and `filter_action=skip`.
- Helpers include `alloc_fake_suite()`, `free_suite_set_at_end()`, and `free_suite_set()`.
- Fake test cases use minimal `struct kunit_case` arrays with dummy run functions and attributes.

## Control Flow
Each test builds small fake suite sets, calls `kunit_filter_suites()` or parser helpers, registers cleanup for allocated suite sets, and asserts the resulting suite/test names, counts, error codes, and skipped statuses. The helpers allocate fake suites under KUnit memory management and schedule filtered suite-set cleanup through KUnit actions.

## Dependencies
The file depends on `<kunit/test.h>`, `<kunit/attributes.h>`, and static executor functions because it is included directly from `executor.c` in built-in KUnit test builds.

## Integration Points
The suite validates executor behavior before KUnit runs real filtered suites. It also indirectly validates `attributes.c` parsing and filtering because executor filtering delegates there.

## Risks
The tests use fake suites with minimal fields, so they do not cover full suite execution after filtering. Direct inclusion in `executor.c` means the test can access static helpers but is only built in the built-in self-test configuration selected by the Makefile.

## Test/Build Signals
Successful execution of `kunit_executor_test` is the primary signal. Build inclusion requires built-in `CONFIG_KUNIT` and built-in `CONFIG_KUNIT_TEST`.

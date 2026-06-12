# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/test_result.py

## Purpose

`test_result.py` defines `LLDBTestResult`, the LLDB test suite's `unittest.TextTestResult` subclass for progress tracking, category filtering, xfail handling, result logging, and build-error presentation.

## Important APIs and Data Structures

- `LLDBTestResult` enforces a singleton through `__singleton__` and publishes itself as `configuration.test_result`.
- `getTerminalSize()` detects terminal dimensions with ioctl or environment fallback.
- Category methods include `_getFileBasedCategories`, `getCategoriesForTest`, `hardMarkAsSkipped`, `checkExclusion`, and `checkCategoryExclusion`.
- Result overrides include `startTest`, `addSuccess`, `addError`, `addCleanupError`, `addFailure`, `addExpectedFailure`, `addSkip`, `addUnexpectedSuccess`, and `stopTest`.
- Build-error handling uses `build_exception.BuildError` to replace Python traceback output with command/build context.

## Control Flow

Construction registers the singleton and derives output formatting from `configuration.suite.countTestCases()`. `startTest` applies category and explicit skip filters before incrementing and printing the counter. Result callbacks then map unittest outcomes into LLDB result labels: `PASS`, `FAIL`, `XFAIL`, `XPASS`, `UNSUPPORTED`, and `CLEANUP ERROR`. Failure paths mark test objects when they expose marker methods and update `configuration.sdir_has_content`; category-enabled failures update `configuration.failures_per_category`.

## Dependencies

The module depends on Python `unittest`, `os`, `traceback`, `inspect`, LLDB test `configuration`, `lldbsuite.lldb_test_root`, and `lldbsuite.test_event.build_exception`.

## Integration Points

`LLDBTestResult` is the reporting bridge between dotest's configuration model and Python unittest execution. It reads category metadata from decorators, class attributes, method attributes, and filesystem `categories` files, and it invokes test-case hooks such as `markFailure`, `markSkippedTest`, and `dumpSessionInfo`.

## Risks

The singleton restriction can break nested or custom unittest runs if not deliberately bypassed. File-based category discovery uses path relationships and `os.path.samefile`, so unusual paths or tests outside the root raise exceptions. `hardMarkAsSkipped` mutates unittest internals on the test method, which is effective but fragile across unittest implementation changes.

## Test/Build Signals

Expected output includes one LLDB-formatted status line per test and correct xfail/xpass conversion for configured tests and categories. Build failures should show command and test directory rather than a long Python traceback. Category-filtered tests should report `UNSUPPORTED`.

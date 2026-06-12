# Research: sources/linux/tools/testing/selftests/tc-testing/TdcResults.py

## Purpose
`TdcResults.py` models tc-testing results and formats them as TAP output. It provides enums and containers used by plugins or the runner to record test status, errors, failure messages, and executed steps.

## Important APIs/Data Structures
`ResultState` has `noresult`, `skip`, `success`, and `fail`. `TestResult` stores `test_id`, `test_name`, `result`, `failmsg`, `errormsg`, and `steps`, with setters/getters and append helpers. `TestSuiteReport` stores a list of `TestResult` objects and can count tests, failures, skips, update by id, and produce TAP text with `format_tap()`.

## Control Flow
Callers create `TestResult`, set status and messages, add it to `TestSuiteReport`, then call `format_tap()`. TAP formatting emits a plan line, then `ok`/`not ok` records; skipped or no-result tests are annotated as skipped, and failures can include executed commands and failure messages.

## Dependencies
It depends only on Python's `enum.Enum`. `valgrindPlugin.py` imports these classes to record memory-check results.

## Integration Points
The result model is used by plugins that create additional test outputs beyond the core tdc case result, especially valgrind memory checks.

## Risks
`TestResult.add_steps()` attempts to append `step` for a string input, but the variable is undefined; string callers will raise `NameError`. Type checks use exact `type(...) == list/str` rather than `isinstance`, so subclasses are not accepted. TAP skip formatting treats `noresult` as skipped, which may hide incomplete execution if not accompanied by a clear error message.

## Test/Build Signals
There is no local unit test. Runtime confidence comes from plugins successfully generating TAP and from failures surfacing when string step additions or malformed result states are used.

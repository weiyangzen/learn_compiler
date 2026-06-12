# Research: sources/linux/tools/testing/selftests/powerpc/include/subunit.h

## Purpose
Declares the small Subunit-style result reporting surface used by PowerPC selftests to announce test start, success, failure, skip, error, finish, and git-version metadata without embedding the implementation in each test.

## Important APIs/Data Structures
Exports `test_start()`, `test_failure_detail()`, `test_failure()`, `test_error()`, `test_skip()`, `test_success()`, `test_finish()`, and `test_set_git_version()`. The API is string-oriented and intentionally avoids larger structures; callers pass test names, messages, and optional details.

## Control Flow
The header only provides prototypes. Runtime flow is caller-driven: a test announces a named case, reports one terminal outcome, and can emit details or global version metadata before the harness finishes.

## Dependencies
Depends only on C linkage and its include guard. The implementation is external to this file, so this header is a contract between tests/harness code and the reporting backend.

## Integration Points
Included by selftest harness utilities that need machine-readable result lines. It sits below individual architecture tests and above the build/link layer that provides the actual functions.

## Risks
Because all functions accept raw strings, malformed names or detail text can break downstream parsers if callers include unexpected newlines. Missing linkage to the implementation will fail at build time rather than compile time.

## Test/Build Signals
A valid build signal is successful compilation of users that include the header and successful linking against the Subunit implementation. Runtime signal is ordered test output with one final result per started test.

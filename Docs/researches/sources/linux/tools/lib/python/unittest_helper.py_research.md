# Research: sources/linux/tools/lib/python/unittest_helper.py

## Purpose
Provides a lightweight test runner wrapper for Python unit tests with filtering, environment injection, and compact colored summaries.

## Important APIs/Data Structures
`Summary` subclasses `unittest.TestResult` and stores hierarchical `test_results`. `flatten_suite()` flattens nested suites. `TestUnits.parse_args()` builds the standard CLI, and `TestUnits.run()` discovers, filters, executes, and exits with a shell-friendly status. `run_unittest(fname)` is the simple entry point.

## Control Flow
`run()` parses arguments, patches `os.environ`, discovers tests from the caller file if no suite is supplied, flattens the suite, optionally filters by `-k` regex over method names, selects `Summary` unless verbose output is high, then runs `unittest.TextTestRunner`.

## Dependencies
Uses `argparse`, `atexit`, `os`, `re`, `unittest`, `sys`, and `unittest.mock.patch`.

## Integration Points
Intended to be imported by individual test modules under `if __name__ == "__main__": run_unittest(__file__)`.

## Risks
The process always calls `sys.exit()`, which is awkward for embedding. The verbose `TextTestRunner.run` lambda monkeypatch is unusual and can surprise callers. Summary grouping assumes conventional `module.class.method` IDs.

## Test/Build Signals
Validate quiet/verbose modes, `-k` filtering, bad regex handling, failfast propagation, environment overrides, skipped/failing/erroring tests, and non-TTY color disabling.

# Research: sources/linux/tools/testing/selftests/tc-testing/plugin-lib/valgrindPlugin.py

## Purpose
`valgrindPlugin.py` optionally wraps the command under test in Valgrind and records a separate memory-check result for each tc-testing case.

## Important APIs/Data Structures
Class `SubPlugin(TdcPlugin)` maintains TAP text and a `TestSuiteReport`. It adds `-V/--valgrind`, rewrites execute-stage commands to prepend `VALGRIND_BIN` and leak-check options, parses `vgnd-<testid>.log`, and creates `TestResult` objects with `ResultState`.

## Control Flow
When `--valgrind` is enabled, `adjust_command()` inserts Valgrind arguments before execute commands. `post_execute()` reads the generated log, matches leak and error-summary regexes, and records success or failure. `post_suite()` marks remaining memory tests skipped after earlier aborts and removes logs unless verbosity is high.

## Dependencies
It depends on `TdcPlugin`, `TdcResults`, `tdc_config.ENVIR['VALGRIND_BIN']`, Valgrind output format, Python regex, and per-test ids/names supplied in args.

## Integration Points
The plugin layers memory checking onto existing tc tests without changing JSON definitions. Results can be combined with normal tdc TAP-style reporting.

## Risks
`pre_suite(self, testcount, testist)` references `testlist`, a name not defined by that parameter, which can fail when called. The `possibly_lost` regex appears to omit whitespace before `bytes`, reducing detection reliability. Log filenames are global to the working directory and may collide across concurrent runs.

## Test/Build Signals
With `--valgrind`, command lines should include Valgrind and `vgnd-*.log` files should be parsed. Failures are reported as memory leak check results with appended log content.

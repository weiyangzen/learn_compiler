# Research: sources/linux/tools/testing/kunit/kunit_parser.py

## Purpose
Extracts KTAP/TAP from kernel logs, parses nested KUnit test results into a tree, prints human-readable progress, and computes aggregate statuses.

## Important APIs/data structures
Core structures are `Test`, `TestStatus`, `TestCounts`, and lazy `LineStream`. Regex parsers recognize KTAP/TAP headers, subtest headers, plans, results, skips, executor errors, and kernel stop markers. Public helpers include `extract_tap_lines()`, `parse_run_tests()`, `print_test()`, and `print_summary_line()`.

## Control flow
`extract_tap_lines()` scans kernel output until a KTAP/TAP header, strips printk prefixes, and stops on panic/halt markers. `parse_run_tests()` creates a stream and calls recursive `parse_test()`, which parses headers, plans, diagnostics, child tests, and result lines. `bubble_up_test_results()` aggregates leaf statuses, then printing helpers emit headers, failures, footers, and summary lines.

## Dependencies
Depends on regex, textwrap, dataclasses, enums, typing, and `kunit_printer.Printer`. It receives iterables from `kunit_kernel.run_kernel()` or files/stdin through `kunit.py parse`.

## Integration points
`kunit.py` uses parser counts to decide process exit status and to generate JSON through `kunit_json`. `kunit_tool_test.py` supplies many fixture logs that document accepted KTAP variants.

## Risks
The parser is permissive and recursive; malformed or interrupted TAP can yield synthetic crashed/no-tests entries and parser errors rather than hard exceptions. Prefix stripping assumes a stable prefix length after the first TAP header. Late or missing plans are tolerated in some cases, which can hide format regressions unless tests assert counts.

## Test/build signals
`KUnitParserTest` covers prefix handling, nested logs, failures, skipped tests, crashes, no output, no plans, attributes, failure summaries, and late plans. End-to-end signal is a correct summary line and `TestCounts` matching fixture expectations.

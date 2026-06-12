# Research: sources/linux/scripts/dtc/of_unittest_expect

## Purpose
`of_unittest_expect` is a Perl helper for reading verbose Linux devicetree unittest console logs. It identifies messages bracketed by `EXPECT` and `EXPECT_NOT` markers, highlights expected messages, reports missing or unexpected messages, and summarizes expectation statistics.

## Important APIs/Data Structures
- Command-line options are parsed with `Getopt::Long`: `--hide-expect`, `--line-num`, `--no-expect-stats`, `--no-strip-ts`, `--verbose`, `--version`, and help aliases.
- `compare($expect, $got)` matches literal text plus special placeholders `<<int>>`, `<<hex>>`, and `<<all>>`.
- Arrays such as `@exp_begin_stack`, `@exp_found_or_begin`, `@expnot_begin_stack`, and `@expnot_found_or_begin` track nested begin/end markers and matched log lines.
- Counters track found/missing EXPECT and EXPECT_NOT states, unittest FAIL lines, and internal errors.

## Control Flow
After option validation and single-log-file enforcement, the script reads the log line by line. It optionally strips kernel-style timestamps, detects EXPECT begin/end and EXPECT_NOT begin/end lines, maintains stacks, and suppresses marker lines unless verbose output is requested. Non-marker lines are classified as unittest start/end, FAIL, expected match, unexpected EXPECT_NOT match, or ordinary output. At EOF it prints statistics unless disabled and reports unmatched begin markers.

## Dependencies
- Requires Perl with `Getopt::Long` and `Text::Wrap`.
- Expects kernel devicetree unittest messages with prefix `### dt-test ### ` and marker forms `EXPECT \ :`, `EXPECT / :`, `EXPECT_NOT \ :`, and `EXPECT_NOT / :`.

## Integration Points
- Supports Linux `drivers/of/unittest.c` workflows by post-processing console output.
- Can be used in manual or CI log triage to separate expected kernel warnings from real unittest failures.
- Prefixes output lines with `ok`, `**`, `->`, `>>`, or spaces to make status visible to readers.

## Risks
- The script depends on exact marker text and prefix formatting; changes in kernel unittest logging can break matching.
- Placeholder matching is intentionally small and lower-case hex oriented; unexpected formats may be reported missing.
- Stack handling for nested expectations is subtle, and malformed begin/end ordering can produce misleading follow-on reports.
- It prints detected issues to STDOUT rather than STDERR by design, which CI wrappers must account for.

## Test/Build Signals
- Build signal: `perl -c sources/linux/scripts/dtc/of_unittest_expect` succeeds.
- Functional signal: a synthetic log with matching EXPECT, missing EXPECT, matching EXPECT_NOT, and unittest FAIL lines produces the expected prefixes and counter summary.
- Option signal: `--hide-expect`, `--line-num`, `--no-strip-ts`, and `--no-expect-stats` alter output without changing matching decisions.

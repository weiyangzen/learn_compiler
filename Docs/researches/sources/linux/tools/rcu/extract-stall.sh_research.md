# Research: sources/linux/tools/rcu/extract-stall.sh

## Purpose
This shell script extracts RCU CPU stall warning blocks from a console or dmesg log. It prints configurable context before and after each matching stall line and filters out noisy clocksource lines.

## Important APIs/Data Structures
The script exposes `usage()` and relies on positional arguments: log path, optional preceding line count, and optional trailing line count. The AWK program uses a `last[]` rolling buffer and a `suffix` countdown to print trailing context.

## Control Flow
The script first validates that `$1` is a readable regular file. It prints the file name, sets defaults of three preceding lines and ten trailing lines, and runs AWK over the file. AWK shifts each input line into the history buffer while not inside a suffix window. When `/detected stall/` matches, it emits the saved history and starts printing trailing lines. The output then has carriage returns removed and `clocksource` lines excluded.

## Dependencies
It depends on POSIX shell utilities, `awk`, `tr`, `grep`, and readable kernel log text. It does not inspect live kernel state.

## Integration Points
The integration point is a dmesg/console log produced by RCU stall diagnostics. It can be used in bug-report triage pipelines because it emits compact stall-focused excerpts.

## Risks
Only lines matching `detected stall` trigger extraction, so format changes or different wording can be missed. `grep -v clocksource` may remove context lines that happen to contain that word. The initial stall line is part of the preceding context behavior, so unusual line ordering can affect output.

## Test/Build Signals
There is no build step. A valid run prints the input file path and any extracted blocks separated by blank lines. Invalid input exits with status 1 after printing usage and an error message.

# Research: sources/llvm-project/libcxx/utils/parse-spec-results

## Purpose
Extracts SPEC CPU result tables from CSV reports and emits filtered CSV or LNT flat metrics.

## Important APIs/Data Structures
`parse_table(rows, table_title)` scans CSV rows for either `Full Results Table` or `Selected Results Table`, returning `(headers, rows)`. `main(argv)` handles `--table`, `--output-format`, `--extract`, `--keep-not-run`, and `--keep-failed`.

## Control Flow
For each file, CSV rows are parsed until the chosen table is found. Headers across files must match. Rows are filtered by `Base Status`, optionally narrowed to selected columns, then printed as CSV or LNT. LNT mode uses `Benchmark` and `Est. Base Run Time`.

## Dependencies
Uses Python `argparse`, `csv`, and `sys`. It depends on SPEC CSV report formatting, including title rows, blank separators, and status/header names.

## Integration Points
Called by `run-spec-benchmark` to validate build/run status and to convert SPEC outputs for LNT/performance tracking.

## Risks
Assertions enforce table shape and header consistency, so optimized Python mode would weaken diagnostics. `--extract` is intentionally CSV-only. Status filtering assumes exact `NR`, `CE`, and `RE` markers.

## Test/Build Signals
Expected signals are stable CSV output or LNT lines such as `<benchmark>.execution_time <time>`. SPEC failures are detected indirectly through `Base Status`.

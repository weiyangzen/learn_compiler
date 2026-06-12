# Research: sources/gcc/libvtv/scripts/sum-vtv-counts.c

## Purpose
This utility post-processes `-fvtv-counts` logs. It aggregates per-file virtual-call accounting, emits global totals, and optionally highlights translation units whose verification coverage is poor.

## Important APIs/Data Structures
- The public surface is just `main` plus a small `usage` helper.
- The important data fields are the per-line tuple `filename total verified regset regpair unused` and the running totals `sum_vcalls`, `sum_verified`, `sum_regset`, `sum_regpair`, and `sum_unused`.

## Control Flow
Argument parsing accepts an input file and optional `--verbose`, opens the source log and a sibling `.summary` output file, then scans each whitespace-delimited record with `fscanf`.
For every row it updates the global counters. In verbose mode it also emits per-file warnings when coverage is below 90% and the file had at least 20 virtual calls.
At EOF it writes the final totals and percentage to the summary file.

## Dependencies
It depends only on the C standard library and on the log format produced by the VTV compiler instrumentation.

## Integration Points
The tool is not part of the runtime path; it integrates with performance and coverage investigations around VTV instrumentation quality.

## Risks
- The parser trusts a fixed six-column whitespace format, so any future log format change will silently corrupt the summary.
- Percentage math uses integer division for totals, which is adequate for headline reporting but intentionally low precision.
- File and path buffers are fixed at 1024 bytes.

## Test/Build Signals
Its build signal is that it compiles as a tiny standalone C utility. Its runtime signal is the creation of `<input>.summary` with aggregate counts and, in verbose mode, targeted low-coverage entries.

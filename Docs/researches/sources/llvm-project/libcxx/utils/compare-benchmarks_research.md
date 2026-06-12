# Research: sources/llvm-project/libcxx/utils/compare-benchmarks

## Purpose
Compares LNT-format benchmark result files as text tables, HTML charts, or KPI summaries.

## Important APIs/Data Structures
parse_lnt, plain_text_comparison, create_chart, produce_kpis, main and options --metric/--filter/--ignore-under/--sort/--format/--series-names/--noise-threshold/etc.

## Control Flow
The script parses each LNT text input into benchmark metric rows, builds pandas DataFrames, outer-merges by benchmark, computes differences for two inputs, filters/sorts, then emits tabulated text, Plotly HTML chart, or KPI percentages with noise/top-performer thresholds.

## Dependencies
Depends on numpy, pandas, plotly, tabulate, statistics, argparse, tempfile, and LNT text file format.

## Integration Points
Used after benchmark-historical or LNT collection to inspect performance differences across commits/builds.

## Risks
Geomean requires positive non-null values. Text mode only supports two files; non-benchmark sort also requires two files. Chart/KPI dependency availability is external.

## Test/Build Signals
Signals are generated table/chart/KPI output and parser/validation errors for malformed inputs or incompatible options.

# Research: sources/llvm-project/libcxx/utils/parse-google-benchmark-results

## Purpose
Converts one or more Google Benchmark JSON result files into either CSV rows or LNT flat text suitable for LLVM performance ingestion.

## Important APIs/Data Structures
The script exposes a `main(argv)` CLI. It parses `filename`, `--timing`, and `--output-format`. Internally it builds `headers = ['Benchmark', timing]` and `rows = [[benchmark name, selected timing], ...]`.

## Control Flow
Argument parsing validates timing/output choices. Each input JSON file is loaded, `js['benchmarks']` is traversed, and the requested timing key is extracted. CSV output uses `csv.writer`; LNT output rewrites benchmark names by replacing `.` and spaces with `_`, then prints `<benchmark>.execution_time <value>`.

## Dependencies
Uses Python standard modules `argparse`, `csv`, `json`, and `sys`. Input schema is the Google Benchmark JSON schema containing a top-level `benchmarks` array.

## Integration Points
Feeds benchmark results into CSV tools or `lnt importreport`. It complements historical visualization and benchmark-running utilities that expect LNT-style metric lines.

## Risks
Missing timing keys raise `RuntimeError`. The LNT metric name is always `execution_time` even when `cpu_time` is selected, so consumers must rely on invocation context. Only minimal name escaping is performed.

## Test/Build Signals
Healthy output is a header plus rows in CSV mode, or one LNT metric line per benchmark in LNT mode. Malformed JSON/schema errors fail immediately.

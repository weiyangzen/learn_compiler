# Research: sources/llvm-project/libcxx/utils/parse-time-output

## Purpose
Parses `/usr/bin/time` textual output and converts selected resource metrics into LNT flat text under a supplied benchmark name.

## Important APIs/Data Structures
`main(argv)` defines the CLI. `field_mapping` maps logical metric names (`instructions`, `max_rss`, `cycles`, `peak_memory`) to exact text descriptions emitted by the platform time command.

## Control Flow
The script reads each line, matches an integer followed by a description, and stores matching metrics. It prints `<benchmark>.<metric> <value>` for every metric discovered.

## Dependencies
Uses Python `argparse`, `re`, and `sys`. It expects the BSD/macOS-style `/usr/bin/time -l` labels used by `run-spec-benchmark`.

## Integration Points
Called by `run-spec-benchmark` after SPEC execution to add resource counters to the same LNT stream as SPEC runtime results.

## Risks
The `--extract` option is parsed into `to_extract`, but that list is never used; all recognized metrics present in the file are emitted. GNU `time` output formats will not match the current field names.

## Test/Build Signals
Successful output is one LNT line per recognized metric. Missing labels produce no line rather than an explicit failure.

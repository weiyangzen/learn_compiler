# Research: sources/linux/tools/perf/tests/shell/lib/perf_json_output_lint.py

## Purpose
Validates line-oriented JSON output from perf stat against expected keys, value types, and field counts for different aggregation modes.

## Important APIs/Data Structures
Uses argparse flags for output mode, `json.loads`, key validation map, `isfloat`, `isint`, `is_counter_value`, and `is_metric_value`.

## Control Flow
Reads JSON lines, wraps them in an array, chooses expected item counts based on flags, validates each object's field count with exceptions for metrics/thresholds, rejects unexpected keys except in metric-only mode, and type-checks values.

## Dependencies
Requires Python JSON parser and perf stat JSON output supplied via stdin or file.

## Integration Points
Shared lint utility for perf stat JSON shell tests outside this listed subset.

## Risks
Schema changes require updates. The parser assumes each input line is a complete JSON object fragment.

## Test/Build Signals
Raises with diagnostic input on validation failure; exits 0 on valid output.

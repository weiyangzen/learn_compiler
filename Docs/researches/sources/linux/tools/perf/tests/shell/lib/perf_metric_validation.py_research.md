# Research: sources/linux/tools/perf/tests/shell/lib/perf_metric_validation.py

## Purpose
Collects perf stat metric values and validates metric sanity/ranges/relationships using a JSON rule file.

## Important APIs/Data Structures
Defines `TestError` and `Validator`. Important fields include rules, metric set, skiplist, workloads, results, pass/fail counters, and debug output paths. Important methods include `parse_perf_metrics`, `create_rules`, `collect_perf`, `convert`, `pos_val_test`, `single_test`, `relationship_test`, and `test`.

## Control Flow
The CLI loads rules and optional metric filters, discovers supported metrics via `perf list -j --details metrics`, creates relationship and percent rules, then for each workload collects `perf stat --cputype <type> -j -M <metric> -a` output. It converts JSON metric rows to lowercase metric values, runs positive-value checks, relationship checks, and single-metric bounds, optionally rerunning failures with longer workloads.

## Dependencies
Requires Python, perf stat JSON metric output, the rule JSON file, and workloads runnable from shell-split strings.

## Integration Points
Used by perf metric validation shell tests to verify metric definitions against runtime values and relationships.

## Risks
There are implementation hazards: `get_bounds` references `alias[ub]` while handling lower bounds, `evaluate_formula` mixes list and scalar arithmetic in `*`/`/` branches, and workload splitting is simple whitespace splitting.

## Test/Build Signals
Exit code is nonzero when `errlist` is nonempty. Debug mode writes expanded rules and collected data JSON.

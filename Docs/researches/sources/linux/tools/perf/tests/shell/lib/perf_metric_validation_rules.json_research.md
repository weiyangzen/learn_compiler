# Research: sources/linux/tools/perf/tests/shell/lib/perf_metric_validation_rules.json

## Purpose
Defines metric validation skip lists and relationship/single-metric rules for `perf_metric_validation.py`.

## Important APIs/Data Structures
Top-level keys are `SkipList` and `RelationshipRules`. Each rule includes `RuleIndex`, `Formula`, `TestType`, bounds, tolerance, description, and metric name/alias entries.

## Control Flow
No executable control flow. The Python validator reads this file, filters unsupported/skipped metrics, reindexes rules, and adds generated percent-metric bounds.

## Dependencies
Depends on metric names emitted by `perf list -j --details metrics` and `perf stat -M`.

## Integration Points
Policy input for runtime metric validation. It encodes relationships such as memory bandwidth totals, TMA hierarchy sums, utilization ordering, and frequency ranges.

## Risks
Metric naming drift or platform-specific unsupported metrics can disable rules. Bounds may be too strict or too loose for certain systems.

## Test/Build Signals
Indirect: validation passes when collected metrics satisfy all applicable rules.

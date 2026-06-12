# Research: sources/linux/tools/perf/pmu-events/common_metrics.py

## Purpose

This Python module defines common perf metric-building helpers shared by architecture-specific metric generators. In this file, the provided helper is `Cycles()`, which returns a metric group describing total cycles and the percentage split across user, kernel, and hypervisor guest privilege contexts.

## Important APIs/Data Structures

The exported API is:

- `Cycles() -> MetricGroup`: constructs and returns a `MetricGroup` named `lpm_cycles`.

Imported metric-building primitives from `metric` are:

- `Event`: wraps perf event selector strings.
- `Metric`: represents one named metric with description, expression, and unit.
- `MetricGroup`: groups related metrics and carries a group description.
- `d_ratio`: builds a guarded ratio expression for percentage metrics.

Within `Cycles()`, the key event expressions are `cpu\\-cycles:kHh` for kernel-side cycles excluding user and guest, `cpu\\-cycles:G` for guest cycles excluding host, and `cpu\\-cycles:uH` for user cycles excluding kernel, hypervisor, and guest. These are summed into `cyc`, then reused by four metrics.

## Control Flow

`Cycles()` constructs three `Event` objects, adds them to produce a total-cycle expression, and returns a `MetricGroup` containing four `Metric` objects: total cycles, user percentage, kernel percentage, and guest percentage. There is no module-level execution other than imports.

## Dependencies

The module depends on the local `metric` module and its expression algebra. It also depends on perf's event modifier semantics for `cpu-cycles` qualifiers such as `k`, `H`, `h`, `G`, and `u`. The meaning of the computed percentages is tied to those perf modifiers being parsed consistently by downstream tooling.

## Integration Points

`arm64_metrics.py` imports `Cycles()` and includes it in its generated ARM64 metric group. Other architecture-specific metric generators can reuse the same function to keep privilege-level cycle metrics consistent across PMU event sets.

## Risks

The main risk is modifier semantics. If perf changes or architecture support differs for `cpu-cycles` modifiers, the split can become misleading or fail to parse. The total expression is the sum of the three filtered events rather than an unmodified cycle event, so omitted privilege states or unsupported qualifiers affect both numerator and denominator. String escaping of `cpu\\-cycles` must remain compatible with the metric expression encoder.

## Test/Build Signals

Tests should instantiate `Cycles()` and encode it through the metric JSON encoder used by architecture scripts. Generated JSON should contain `lpm_cycles_total`, `lpm_cycles_user`, `lpm_cycles_kernel`, and `lpm_cycles_guest`, with percentage metrics using `100%` units and total cycles using `cycles`. Runtime validation should confirm perf accepts the generated event expressions on target architectures.

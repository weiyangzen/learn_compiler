# Research: sources/linux/tools/perf/pmu-events/arch/common/common/metrics.json

## Purpose
This file defines 17 common perf metrics that are available independently of a specific CPU event directory when their component events are supported. The metrics cover CPU utilization, context switches, migrations, page faults, IPC, stalled cycles per instruction, frontend/backend idle ratios, event frequencies, and cache/TLB miss rates.

## Important APIs/data structures
The records use `MetricName`, `MetricExpr`, `MetricGroup`, `BriefDescription`, `ScaleUnit`, and optional fields such as `DefaultShowEvents`, `MetricConstraint`, and `MetricThreshold`. Representative metric names are `CPUs_utilized`, `cs_per_second`, `migrations_per_second`, `page_faults_per_second`, `insn_per_cycle`, `stalled_cycles_per_instruction`, `frontend_cycles_idle`, `backend_cycles_idle`, `cycles_frequency`, `branch_miss_rate`, `l1d_miss_rate`, and `itlb_miss_rate`.

## Control flow
Perf parses these metric records during pmu-events generation. At runtime, metric requests are expanded into their referenced legacy hardware, software, tool, or cache events; perf collects the counters and evaluates the `MetricExpr` formula before applying the scale unit or thresholds.

## Dependencies
The metrics depend on common event aliases from `legacy-hardware.json`, `software.json`, and `tool.json`, plus architecture-provided cache and TLB aliases where miss-rate metrics are available. They also depend on perf's expression language, including division and time-normalized formulas.

## Integration points
This file is a central consumer of the common event tables and provides default high-level analysis for perf stat. It integrates with CPU-specific event directories by using generic names where possible, allowing the same metric names to work across architectures.

## Risks
Metrics can fail or be hidden when any referenced event is unavailable on the active PMU. Ratio metrics are sensitive to zero denominators, multiplexing, and event semantics that differ across architectures. Threshold values can also become misleading if hardware behavior changes.

## Test/build signals
Signals include successful metric expression parsing, no unresolved common event aliases, and generated metric table compilation. Runtime checks include `perf stat -M insn_per_cycle,branch_miss_rate` and default metric display tests on systems that expose the referenced events.

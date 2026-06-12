# Research: sources/linux/tools/perf/pmu-events/arch/common/common/legacy-hardware.json

## Purpose
This file defines 14 common legacy hardware event aliases for perf. It maps familiar names such as cycles, instructions, cache references, branches, branch misses, bus cycles, frontend/backend stalled cycles, and reference cycles into legacy perf hardware configurations.

## Important APIs/data structures
Each JSON object uses `EventName`, `LegacyConfigCode`, and `BriefDescription`. Important aliases include `cpu-cycles`, `cycles`, `instructions`, `cache-references`, `cache-misses`, `branches`, `branch-instructions`, `branch-misses`, `bus-cycles`, `stalled-cycles-frontend`, `idle-cycles-frontend`, `stalled-cycles-backend`, `idle-cycles-backend`, and `ref-cycles`.

## Control flow
The perf event generator reads this common table and emits aliases that are not tied to a single architecture PMU directory. At runtime, perf maps these names through the legacy hardware event path so commands like `perf stat -e cycles,instructions` continue to work uniformly across supported systems.

## Dependencies
The file depends on perf's legacy hardware event ABI and the `LegacyConfigCode` values understood by perf and the kernel. It is intentionally common, so it does not depend on a vendor-specific mapfile.

## Integration points
These aliases are integration points for nearly every perf workflow, including common metrics in `metrics.json` that derive IPC, miss rates, and frequencies from legacy event names. They also bridge user-facing event names to kernel perf event types.

## Risks
Because the names are universal and heavily used, changing an alias or config code can break scripts and metric expressions. Some hardware may not support every legacy event, so availability still depends on the active PMU even though the aliases are common.

## Test/build signals
Signals include generated alias table compilation and `perf list` showing the legacy hardware names. Runtime smoke tests include `perf stat -e cycles,instructions,branch-misses` on a simple command and metric tests that rely on these aliases.

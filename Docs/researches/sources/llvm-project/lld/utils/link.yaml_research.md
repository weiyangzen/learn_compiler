# Research: sources/llvm-project/lld/utils/link.yaml

## Purpose
This YAML file defines the LNT schema for lld link benchmarks, including run fields, machine fields, and metrics collected by the benchmark utility.

## Important APIs/Data Structures
- `format_version` and `name: link` identify the benchmark suite schema.
- Fields/metrics declared include `llvm_project_revision`, `hardware`, `os`, `branch-misses`, `stalled-cycles-frontend`, `branches`, `context-switches`, `cpu-migrations`, `cycles`, `instructions`, `seconds-elapsed`, `page-faults`, `task-clock`.
- Each metric records type metadata and whether larger values are better.

## Control Flow
- There is no executable control flow; LNT consumes the document as declarative schema.
- The companion benchmark script emits JSON whose metric names must match this YAML configuration.

## Dependencies
- Depends on LNT YAML schema conventions.
- The metric names align with Linux `perf stat` output parsed by `benchmark.py`.

## Integration Points
- Integrates submitted lld benchmark runs into an LNT server database named `link`.
- Provides the contract between local measurement scripts and server-side metric interpretation.

## Risks
- Renaming metrics without updating parsers or historical data can split time series.
- All listed metrics are marked `bigger_is_better: false`; that assumption must remain valid for new metrics.

## Test/Build Signals
- Build/test signal is successful LNT import of benchmark submissions using this schema.
- No local build target is declared in this YAML file.

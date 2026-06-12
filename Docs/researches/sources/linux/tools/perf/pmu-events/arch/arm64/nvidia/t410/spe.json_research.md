# Research: sources/linux/tools/perf/pmu-events/arch/arm64/nvidia/t410/spe.json

## Purpose
This file defines 10 NVIDIA T410 statistical profiling extension related PMU events. The events describe the flow of sampled operations through the SPE pipeline, including sampled population, feed, filtering, collision, and per-operation-class feed counters.

## Important APIs/data structures
Each JSON object uses `ArchStdEvent` plus `PublicDescription`. The event names are `SAMPLE_POP`, `SAMPLE_FEED`, `SAMPLE_FILTRATE`, `SAMPLE_COLLISION`, `SAMPLE_FEED_BR`, `SAMPLE_FEED_LD`, `SAMPLE_FEED_ST`, `SAMPLE_FEED_OP`, `SAMPLE_FEED_EVENT`, and `SAMPLE_FEED_LAT`.

## Control flow
During perf's build, the event generator imports these standard Arm SPE-related aliases into the T410 generated event table. During profiling, perf resolves these aliases through the generated table and programs the PMU counters used to characterize sample admission and filtering behavior.

## Dependencies
The file depends on Arm64 standard event definitions for all `ArchStdEvent` names. It also depends on the T410 CPU map and on perf's handling of SPE-related PMU events in the general event alias infrastructure.

## Integration points
The events integrate with perf list/stat for named counter discovery and with profiling workflows that use SPE sampling. They are adjacent to T410 retired and speculative-operation files because sample feed classifications can be compared with instruction, branch, load, store, operation, event, and latency behavior.

## Risks
The absence of local `EventCode` fields means any mismatch between the standard-event catalog and the aliases here is fatal to generation or runtime lookup. SPE terminology can be vendor- and architecture-version sensitive, so descriptions must be checked when Arm standard definitions evolve.

## Test/build signals
Expected signals are successful JSON parsing, no unknown `ArchStdEvent` diagnostics, and generated perf tables that expose all 10 sample events. On capable hardware, `perf list` should show these aliases and `perf stat` should accept them without event parsing errors.

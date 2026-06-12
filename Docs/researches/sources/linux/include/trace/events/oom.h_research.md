# Research: sources/linux/include/trace/events/oom.h

## Purpose
Defines the `oom` trace system for OOM score changes, reclaim/compaction retry decisions, victim marking, and OOM reaper activity.

## Important APIs/Data Structures
`oom_score_adj_update`, `reclaim_retry_zone`, `mark_victim`, `wake_reaper`, `start_task_reaping`, `finish_task_reaping`, `skip_task_reaping`, and `compact_retry` when `CONFIG_COMPACTION` is enabled. Important data includes `struct task_struct`, zone identifiers, watermarks, reclaimable/free pages, order, priority, and compaction outcomes.

## Control Flow
Memory-management call sites emit events as OOM scores change, reclaim evaluates zones, tasks are selected or skipped, the reaper starts/finishes, and compaction retry logic runs. Trace entries snapshot task identity and memory counters at each decision point.

## Dependencies
Includes `linux/tracepoint.h` and `trace/events/mmflags.h`; compaction tracing is conditional on `CONFIG_COMPACTION`.

## Integration Points
OOM and reclaim paths expose these probes to memory debugging workflows, allowing correlation between allocation failure, reclaim viability, compaction retries, victim choice, and reaper completion.

## Risks
Events can include task names, pids, and memory layout signals. Counter interpretation depends on zone state at the instant of tracing. Conditional compaction support changes event availability.

## Test/Build Signals
Build signals include successful compilation with and without compaction. Runtime signals are OOM events during controlled memory pressure, plus reclaim/compaction retry records with expected order/priority fields.

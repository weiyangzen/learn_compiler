# Research: sources/linux/include/linux/psi_types.h

## Purpose
Defines the core data structures and enumerations used by Pressure Stall Information accounting.

## Important APIs/Data Structures
Important enums are `psi_task_count`, `psi_res`, `psi_states`, and `psi_aggregators`. Structures include `psi_group_cpu`, `psi_window`, `psi_trigger`, and `psi_group`; disabled builds expose an empty `struct psi_group`.

## Control Flow
Per-CPU scheduler updates modify task counts, state masks, and time buckets in `psi_group_cpu`. Aggregators compare `times_prev`, update totals and averages, and triggers use windows and rate limiting to generate pollable events.

## Dependencies
Includes kthread, seqlock, types, kref, and waitqueue headers.

## Integration Points
`linux/psi.h`, scheduler accounting, cgroup PSI state, and pressure trigger polling all consume these definitions.

## Risks
The structures are concurrency-heavy and cacheline-sensitive. State count changes must remain aligned with `NR_PSI_STATES` array dimensions and optional `CONFIG_IRQ_TIME_ACCOUNTING`.

## Test/Build Signals
Build with `CONFIG_PSI`, `CONFIG_IRQ_TIME_ACCOUNTING`, and PSI disabled; runtime pressure accounting and trigger tests validate the structure contract.

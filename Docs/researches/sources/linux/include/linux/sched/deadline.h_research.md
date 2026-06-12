# Research: sources/linux/include/linux/sched/deadline.h

## Purpose
Provides helpers and declarations for SCHED_DEADLINE priority classification, deadline ordering, and root-domain bandwidth accounting.

## Important APIs/Data Structures
Defines `dl_prio()`, `dl_task()`, `dl_time_before()`, `dl_add_task_root_domain()`, `dl_clear_root_domain()`, `dl_clear_root_domain_cpu()`, `dl_task_needs_bw_move()`, `dl_bw_visited()`, `dl_server()`, `dl_task_of()`, and `dl_is_implicit()` plus `dl_cookie`.

## Control Flow
Deadline priority values are negative relative to RT/normal classes, so `dl_prio()` checks `prio < MAX_DL_PRIO`. Deadline time comparison casts the subtraction to signed 64-bit to handle wrap. Root-domain helpers coordinate bandwidth state when CPU masks or domains change.

## Dependencies
Includes `linux/sched.h`; depends on `struct sched_dl_entity`, `struct root_domain`, cpumasks, and priority constants from scheduler headers.

## Integration Points
Used by scheduler class code, cpusets, affinity changes, deadline bandwidth admission, and PI-boost aware classification paths.

## Risks
`dl_task()` reports PI-boosted tasks as deadline by priority; policy-based checks are needed when boost should be ignored. Bandwidth moves must be synchronized with root-domain changes or admission accounting can be wrong.

## Test/Build Signals
Build with deadline scheduling and root-domain code. Runtime signals include deadline admission tests, CPU affinity/cpuset moves, and wrap-safe deadline ordering tests.

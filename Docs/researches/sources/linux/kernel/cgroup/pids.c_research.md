# Research: sources/linux/kernel/cgroup/pids.c

## Purpose
This file implements the pids cgroup controller, which limits the number of tasks that can be created in a cgroup subtree. It enforces limits on fork, tracks hierarchical usage, exposes current and peak counts, and emits events when limits reject forks.

## Important APIs and Data Structures
The main structure is `struct pids_cgroup`, containing a css, atomic `counter`, atomic `limit`, a `watermark`, event cgroup files, and local/hierarchical event counters. Important helpers are `pids_try_charge()`, `pids_charge()`, `pids_uncharge()`, `pids_cancel()`, `pids_event()`, `pids_can_fork()`, `pids_cancel_fork()`, `pids_release()`, and the cgroup file readers/writers for `pids.max`, `pids.current`, `pids.peak`, `pids.events`, and `pids.events.local`.

## Control Flow
On fork, `pids_can_fork()` charges one task to the destination css_set pids cgroup and all ancestors. If any limit would be exceeded, it rolls back the partial charge, records events, notifies cgroup files, and returns `-EAGAIN`. If fork later aborts, `pids_cancel_fork()` uncharges. Task exit releases the charge through `pids_release()`.

Migration is organizational rather than policy-enforced: `pids_can_attach()` charges the destination and uncharges the source even if this places the destination above its limit, and `pids_cancel_attach()` reverses that on migration failure. Writing `pids.max` accepts either `max` or a non-negative value below `PIDS_MAX`.

## Dependencies
The file depends on cgroup taskset and fork hooks, task css lookup, atomic64 counters, PID limit constants, cgroup file notification, cgroup root flags for local pids events, kernfs cftypes, and seq_file output.

## Integration Points
`pids_cgrp_subsys` registers css allocation/free, attach/cancel_attach, fork/cancel_fork, release, and both legacy and default cftypes. The fork path uses the controller as a hard gate for process creation, while migration paths update accounting without denying moves.

## Risks
Hierarchical charge rollback must precisely undo only the counters already incremented. `pids.current` can exceed `pids.max` after migration by design, so tests and users must not treat that as corruption. Event semantics differ depending on hierarchy mode and `CGRP_ROOT_PIDS_LOCAL_EVENTS`. Watermark updates are intentionally racy and approximate.

## Test and Build Signals
Build coverage requires the pids cgroup controller. Runtime tests should set `pids.max`, fork until `-EAGAIN`, verify `pids.current`, `pids.peak`, `pids.events`, and `pids.events.local`, migrate tasks into a limited cgroup, cancel failed forks and attaches, and exercise nested cgroups where an ancestor limit rejects a child fork.

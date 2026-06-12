# Research: sources/linux/kernel/cgroup/freezer.c

## Purpose
This file implements cgroup v2 freezer behavior in the cgroup core. It tracks requested and effective freeze state, freezes or thaws tasks, maintains frozen counters, propagates frozen state to ancestors, and handles task migration between frozen and non-frozen cgroups.

## Important APIs and Data Structures
Important state lives in `struct cgroup::freezer` and cgroup flags such as `CGRP_FREEZE` and `CGRP_FROZEN`. Public functions include `cgroup_enter_frozen()`, `cgroup_leave_frozen()`, `cgroup_update_frozen()`, `cgroup_freezer_migrate_task()`, and `cgroup_freeze()`. Internal helpers include `cgroup_update_frozen_flag()`, `cgroup_propagate_frozen()`, `cgroup_freeze_task()`, and `cgroup_do_freeze()`.

## Control Flow
`cgroup_freeze()` changes the requested freezer state on a cgroup, then walks descendants to update effective freeze state inherited from ancestors. For each affected live cgroup, `cgroup_do_freeze()` sets or clears `CGRP_FREEZE`, updates freeze timing fields, emits traces, and iterates tasks to set or clear `JOBCTL_TRAP_FREEZE`.

Tasks call `cgroup_enter_frozen()` and `cgroup_leave_frozen()` as they transition into or out of frozen/stopped state. These paths update `nr_frozen_tasks`, recompute `CGRP_FROZEN`, notify `cgroup.events`, and propagate frozen state upward when an entire subtree becomes frozen. Migration uses `cgroup_freezer_migrate_task()` to move frozen counters between source and destination cgroups and force the task to match the destination effective freeze state.

## Dependencies
The file depends on cgroup core hierarchy traversal, `css_set_lock`, `cgroup_mutex`, task signal/jobctl state, scheduler wakeups, tracepoints from `trace/events/cgroup.h`, seqcount-protected freezer timing fields, and cgroup event-file notification.

## Integration Points
The implementation backs the v2 `cgroup.freeze` and `cgroup.events` semantics in cgroup core. It integrates with task signal handling through `JOBCTL_TRAP_FREEZE`, with task migration through cgroup attach paths, and with tracing through freezer notify/freeze/unfreeze trace events.

## Risks
Frozen-state accounting must remain balanced across task state changes and cgroup migration. Races between thawing and refreezing are handled by leaving the frozen counter intact when the cgroup is still freezing, but incorrect ordering can cause transient false thaw/frozen notifications. Kernel threads are skipped and unsupported in frozen cgroups. Empty cgroups and descendants already in the target state still require event notification so user space does not wait forever.

## Test and Build Signals
Build coverage requires cgroup v2 freezer support and scheduler signal freezer paths. Runtime tests should write `cgroup.freeze`, observe `cgroup.events`, freeze populated and empty subtrees, migrate tasks while freezing, thaw under ancestor freeze, ensure kernel threads are ignored, and verify tracepoints and frozen counters remain consistent under concurrent fork/exit/migration.

# Research: sources/linux/kernel/cgroup/legacy_freezer.c

## Purpose
This file implements the legacy cgroup v1 freezer controller. It exposes `freezer.state`, `freezer.self_freezing`, and `freezer.parent_freezing`, maintains per-css freezer state flags, and applies freeze/thaw operations recursively through a v1 hierarchy.

## Important APIs and Data Structures
The main data structure is `struct freezer`, which embeds `struct cgroup_subsys_state` and an integer state bitmask. State bits include `CGROUP_FREEZER_ONLINE`, `CGROUP_FREEZING_SELF`, `CGROUP_FREEZING_PARENT`, and `CGROUP_FROZEN`. Important functions include `cgroup1_freezing()`, `freezer_css_alloc()`, `freezer_css_online()`, `freezer_css_offline()`, `freezer_attach()`, `freezer_fork()`, `freezer_read()`, `freezer_write()`, and `freezer_change_state()`.

## Control Flow
Creation allocates a freezer css and, on online, inherits parent freezing state while incrementing the global freezer static key if needed. Writing `FROZEN` or `THAWED` to `freezer.state` calls `freezer_change_state()`, which walks descendants in preorder and applies either a self-freezing state to the target or inherited parent-freezing state to descendants. Freezing uses `freeze_task()`, thawing uses `__thaw_task()`, and reads call `update_if_frozen()` bottom-up to lazily mark cgroups as fully frozen when all child cgroups and tasks have reached frozen state.

## Dependencies
The file depends on cgroup v1 controller registration, task freezer helpers, `freezer_active` static key, CPU read locks, `freezer_mutex`, css task iteration, task migration callbacks, fork callbacks, kernfs cftypes, and seq_file output.

## Integration Points
`freezer_cgrp_subsys` registers css lifecycle callbacks, attach and fork hooks, and legacy cftypes. `cgroup1_freezing()` is callable by task-freezer code to determine whether a task's v1 freezer is active. The controller affects task migration by forcing newly attached tasks to conform to the destination freezer state.

## Risks
The file warns that the legacy freezer is imperfect and points users to v2 `cgroup.freeze`. State can temporarily disagree with task state during migration, so attach and lazy read-side updates must tolerate inconsistencies. `freezer_active` increments and decrements must match freezing state transitions. Recursive state propagation must keep self and parent freezing bits distinct to avoid thawing descendants still frozen by an ancestor.

## Test and Build Signals
Build coverage requires legacy cgroup freezer support. Runtime tests should mount a v1 freezer hierarchy, write `FROZEN` and `THAWED`, read all three freezer files, migrate tasks into frozen and thawed cgroups, fork inside a frozen cgroup, remove frozen cgroups, and confirm the freezer static key and task states remain balanced.

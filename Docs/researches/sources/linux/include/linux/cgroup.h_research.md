# Research: sources/linux/include/linux/cgroup.h

## Purpose
Exposes the public in-kernel cgroup API: controller registration helpers, cgroup lookup, task migration hooks, iteration macros, reference helpers, task/css accessors, accounting hooks, socket hooks, freezer hooks, and disabled-config stubs.

## Important APIs/Data Structures
- `CGROUP_WEIGHT_MIN/DFL/MAX` standardize v2 weight knobs.
- `struct css_task_iter` and `enum css_task_iter_flags` support task iteration.
- Global objects include `cgrp_dfl_root`, `init_css_set`, `cgroup_mutex`, and `css_set_lock`.
- APIs lookup cgroups by path/fd/id, add/remove `cftype` arrays, notify files, and handle fork/exit lifecycle.
- Iteration macros walk children, descendants, live cgroups, and migration tasksets.
- Inline helpers cover `cgroup_css()`, css/cgroup refs, task css lookup, ancestry checks, names/paths, CPU accounting, socket cgroup data, freezer state, and BPF refs.

## Control Flow
Fork/attach/exit code calls lifecycle hooks; controllers register files and iterate tasksets; readers obtain css/cgroup refs under RCU or cgroup locks; accounting paths charge CPU time to cpuacct and default hierarchy stats; freezer and socket hooks become no-ops when configs are disabled.

## Dependencies
Includes scheduling, lists, cgroupstats, fs/seq/kernfs, jump labels, notifier, namespace, refcount, kernel stat, `cgroup-defs.h`, and `cgroup_namespace.h`.

## Integration Points
Every cgroup controller and many kernel subsystems use this API for membership, accounting, hierarchy walking, and control-file exposure.

## Risks
RCU/refcount rules are strict: returned css pointers must be pinned when used after locks. Iteration macros can see offlining csses, and callers must synchronize their own state. Config stubs can make code appear to work without real isolation.

## Test/Build Signals
Build signals include missing controller symbols from `cgroup_subsys.h`. Runtime tests should cover fork/attach/cancel/post-fork, cftype registration, task iteration, cgroup deletion races, CPU accounting, freezer transitions, socket association, and disabled `CONFIG_CGROUPS` builds.

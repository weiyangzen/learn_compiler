# Research: sources/linux/include/linux/cgroup-defs.h

## Purpose
Provides the foundational cgroup type definitions while avoiding broader cgroup API dependencies. It defines subsystem IDs, cgroup/css flags, core cgroup objects, controller file callbacks, subsystem operations, statistics state, freezer state, roots, and socket cgroup data.

## Important APIs/Data Structures
- `enum cgroup_subsys_id` is generated from `cgroup_subsys.h`.
- `struct cgroup_subsys_state` is the per-controller/per-cgroup state with percpu refcount, tree links, rstat state, and lifecycle flags.
- `struct css_set` groups a task's subsystem states and migration/task lists.
- `struct cgroup` models hierarchy nodes, enabled controllers, population counters, kernfs files, rstat, PSI, BPF, freezer, and ancestors.
- `struct cgroup_root` owns a hierarchy root and kernfs root.
- `struct cftype` defines cgroupfs file handlers.
- `struct cgroup_subsys` defines controller lifecycle/task hooks and file lists.
- `struct sock_cgroup_data` carries per-socket cgroup metadata when enabled.

## Control Flow
This header mostly supplies data models. Inline `cgroup_threadgroup_change_begin/end()` acquire global and optionally per-threadgroup locks around cgroup-sensitive threadgroup changes. Socket helpers read/write net class/prio metadata under config guards.

## Dependencies
Includes list, idr, wait, mutex, RCU, refcount, percpu ref/rwsem, sched, u64 stats, workqueue, BPF cgroup defs, and PSI types.

## Integration Points
`cgroup.h` builds the public helper API on these definitions. Controllers use `cgroup_subsys`, `cftype`, and `cgroup_subsys_state`; networking uses `sock_cgroup_data`.

## Risks
This is ABI-like internal infrastructure: changing structure fields affects many controllers. Locking comments are part of the contract. Config-disabled paths reduce subsystem count to zero, so users must handle empty arrays and stubs.

## Test/Build Signals
Build signals include controller registration failures or structure field mismatches. Runtime signals include cgroup creation/removal, controller online/offline, task migration, rstat flushing, freezer transitions, socket classification, and lockdep coverage.

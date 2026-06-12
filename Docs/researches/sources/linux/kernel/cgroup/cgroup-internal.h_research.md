# Research: sources/linux/kernel/cgroup/cgroup-internal.h

## Purpose

`cgroup-internal.h` is the private interface shared by cgroup implementation files. It defines internal cgroup mount context state, open-file state, css_set/cgroup association records, migration tasksets, trace path helpers, iteration macros, reference helpers, and cross-file prototypes for cgroup core, rstat, namespace, and cgroup v1 support.

## Important APIs and Data Structures

- `TRACE_CGROUP_PATH_LEN`, `trace_cgroup_path_lock`, `trace_cgroup_path`, and `TRACE_CGROUP_PATH()` provide a trace-safe path buffer around cgroup tracepoints.
- `struct cgroup_fs_context` extends kernfs mount context with cgroup root, namespace, root flags, and cgroup v1 mount options such as subsystem mask, hierarchy name, release agent, `all`, `none`, and cpuset clone behavior.
- `cgroup_fc2context()` recovers the cgroup mount context from `struct fs_context`.
- `struct cgroup_file_ctx` stores per-open cgroup file state for namespace-aware output, PSI triggers, task iteration, cgroup v1 pidlists, and peak counters.
- `struct cgrp_cset_link` represents the many-to-many relationship between cgroups and css_sets.
- `struct cgroup_taskset` and `struct cgroup_mgctx` track source/destination css_sets, tasks, and affected subsystems during migration.
- `CGROUP_TASKSET_INIT`, `CGROUP_MGCTX_INIT`, and `DEFINE_CGROUP_MGCTX` provide migration-context initializers.
- `for_each_root()` and `for_each_subsys()` iterate cgroup roots and enabled subsystem slots.
- `notify_on_release()`, `put_css_set()`, and `get_css_set()` are small internal helpers.

The header declares shared functions for root setup, subsystem rebinding, kernfs locking, task migration, attach locking, cgroup mkdir/rmdir/path display, rstat setup, namespace operations, and cgroup v1 mount/proc/release-agent paths.

## Control Flow

The header does not own a standalone runtime flow; it shapes flows in implementation files. Mount setup code fills `struct cgroup_fs_context`, then calls root setup, tree acquisition, or v1 parsing functions declared here. Migration code initializes a `struct cgroup_mgctx`, preloads source and destination css_sets, prepares destinations, migrates tasks, and finalizes cleanup using the declared core functions.

`TRACE_CGROUP_PATH()` conditionally runs only when the trace event's static branch is enabled. It serializes use of a global path buffer with `trace_cgroup_path_lock`, calls `cgroup_path()`, emits the selected tracepoint, and releases the lock.

`put_css_set()` uses a fast refcount decrement path when the css_set will remain alive. If the refcount may hit zero, it takes `css_set_lock`, calls `put_css_set_locked()`, and releases the lock so visible readers do not observe a freed css_set.

## Dependencies

The header depends on cgroup, kernfs, workqueue, list, refcount, and fs parser kernel headers. It assumes global symbols such as `cgroup_mutex`, `css_set_lock`, `cgroup_roots`, `cgroup_subsys[]`, `cgrp_dfl_root`, and cgroup tracepoint helpers exist in companion implementation files and included headers.

Several macros rely on lockdep-aware iteration and RCU. The v1 declarations depend on types from kernfs, seq_file, fs_context, fs_parameter, workqueue, and cftype infrastructure.

## Integration Points

This file is the internal contract between `cgroup.c`, `rstat.c`, `namespace.c`, `cgroup-v1.c`, and optional controller code. It exposes v1 entry points such as `cgroup1_base_files`, `cgroup1_kf_syscall_ops`, `cgroup1_parse_param()`, `cgroup1_get_tree()`, and `cgroup1_reconfigure()` to the cgroup core.

It also connects cgroup open-file contexts to file implementations: the v1 pidlist code stores its cached pidlist in `cgroup_file_ctx.procs1.pidlist`, while generic task iteration uses `cgroup_file_ctx.procs`.

## Risks

- This is a private cross-file ABI; changing structure fields or initialization macros requires coordinated edits across cgroup implementation files.
- `TRACE_CGROUP_PATH()` uses one global path buffer protected by a spinlock. Calling it from contexts with incompatible locking or sleeping behavior would be unsafe.
- `for_each_root()` assumes appropriate RCU or `cgroup_mutex` protection as encoded in the macro.
- Migration structures rely on list-head initialization and careful phase transitions from source to destination css_sets; partial initialization would corrupt migration walks.
- `put_css_set()` must preserve its refcount and locking ordering to avoid freeing css_sets visible to readers.

## Test and Build Signals

- Build signals include successful compilation of all cgroup core objects that include this header, especially `cgroup-v1.o`, `rstat.o`, `namespace.o`, and optional controllers.
- Lockdep-enabled tests are valuable for root iteration, css_set put paths, attach locking, and migration flows.
- Tracepoint tests should enable cgroup trace events and verify path emission without lock warnings.
- Mount and remount tests for cgroup v1 and v2 exercise `struct cgroup_fs_context` fields and the prototypes declared here.

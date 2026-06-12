# Research: sources/linux/kernel/cgroup/cgroup.c

## Purpose

`cgroup.c` is the generic cgroup core for the Linux source subset. It owns hierarchy roots, default and legacy filesystem registration, kernfs directory/file plumbing, controller state creation and teardown, task-to-css-set membership, task migration, fork/exit hooks, cgroup namespace path handling, and exported lookup helpers. It is the central integration point through which individual controllers register `cftype` files and `struct cgroup_subsys` callbacks.

## Important APIs and Data Structures

- Global locks and state: `cgroup_mutex` serializes hierarchy mutations; `css_set_lock` protects `task->cgroups`, css-set task lists, and css-set linkage; `cgroup_threadgroup_rwsem` coordinates fork/migration threadgroup stability.
- Root and subsystem tables: `cgrp_dfl_root`, `cgroup_roots`, `cgroup_subsys[]`, per-subsystem static keys, and masks such as `cgrp_dfl_inhibit_ss_mask`, `cgrp_dfl_implicit_ss_mask`, and `cgrp_dfl_threaded_ss_mask`.
- css-set machinery: `struct css_set`, `css_set_table`, `find_css_set()`, `link_css_set()`, `put_css_set_locked()`, `cgroup_migrate_add_src()`, `cgroup_migrate_prepare_dst()`, and `cgroup_migrate_execute()` maintain task membership across all mounted hierarchies.
- File and cftype APIs: `cgroup_add_cftypes()`, `cgroup_add_dfl_cftypes()`, `cgroup_add_legacy_cftypes()`, `cgroup_rm_cftypes()`, `cgroup_file_notify()`, `cgroup_file_show()`, and kernfs ops route cgroup control files to `read_u64`, `write_u64`, `seq_show`, `write`, and poll callbacks.
- Public lookup and utility APIs: `cgroup_get_from_id()`, `cgroup_get_from_path()`, `cgroup_get_from_fd()`, `cgroup_v1v2_get_from_fd()`, `css_tryget_online_from_dir()`, `css_from_id()`, `cgroup_parse_float()`, and `of_css()`.
- Lifecycle entry points: `cgroup_init_early()`, `cgroup_init()`, `cgroup_wq_init()`, `cgroup_mkdir()`, `cgroup_rmdir()`, `cgroup_can_fork()`, `cgroup_post_fork()`, `cgroup_cancel_fork()`, `cgroup_task_exit()`, `cgroup_task_dead()`, and `cgroup_task_free()`.

## Control Flow

Boot initializes the default root in `cgroup_init_early()`, assigns subsystem IDs and names, and initializes early subsystems. `cgroup_init()` registers base cftypes, initializes the default root with `cgroup_setup_root()`, initializes remaining subsystems, registers their default and legacy cftypes, registers `cgroup`, `cgroup2`, and optional `cpuset` filesystems, and exposes `/proc/cgroups`.

Mounting starts with `cgroup_init_fs_context()`, which selects cgroup namespace ownership and v1/v2 fs-context ops. `cgroup_get_tree()` exposes the default hierarchy for cgroup2, while legacy mounting uses the v1 paths from the included internal interfaces. `cgroup_do_get_tree()` delegates to kernfs and remaps the root dentry for non-init cgroup namespaces. Unmounting goes through `cgroup_kill_sb()`, which may kill non-default roots once empty.

Directory creation enters `cgroup_mkdir()`. It validates names and hierarchy limits, calls `cgroup_create()`, populates base files, creates controller csses for inherited/active controls, and activates the kernfs node. Removal enters `cgroup_rmdir()` and `cgroup_destroy_locked()`, which reject visible tasks and online children, mark the cgroup and associated css-sets dead, remove files and kernfs nodes, update descendant counters, and start a multi-stage css teardown. The teardown path is split across `kill_css_sync()`, `kill_css_finish()`, `css_killed_ref_fn()`, `css_killed_work_fn()`, `css_release_work_fn()`, and `css_free_rwork_fn()` on separate workqueues.

Default-hierarchy controller enablement is driven by writes to `cgroup.subtree_control`. `cgroup_subtree_control_write()` parses `+controller` and `-controller` tokens, validates no-internal-process and threaded-domain rules, saves current masks, changes `subtree_control`, calls `cgroup_apply_control()`, then either finalizes or restores state. `cgroup_apply_control()` propagates masks, creates or shows csses, and migrates descendant tasks to css-sets with the new effective css layout.

Task migration starts from `cgroup.procs`, `cgroup.threads`, `CLONE_INTO_CGROUP`, or internal subtree-control updates. The common path preloads source css-sets, prepares destination css-sets with `find_css_set()`, invokes subsystem `can_attach()` callbacks, commits task list moves under `css_set_lock`, updates freezer state, then invokes subsystem `attach()` callbacks. On failure before commit, earlier `can_attach()` callbacks are unwound with `cancel_attach()`.

Fork handling is split so cgroup state is prepared before the child is exposed. `cgroup_can_fork()` calls `cgroup_css_set_fork()` and subsystem `can_fork()` callbacks. `cgroup_post_fork()` links the child into the selected css-set, runs subsystem `fork()` callbacks, updates cgroup namespace root css-set when needed, and handles races with `cgroup.kill`. Exit and final task release flow through subsystem `exit()`/`release()` callbacks and remove the task from css-set lists.

## Dependencies

This file depends heavily on cgroup internal definitions from `cgroup-internal.h`, public cgroup structures from the Linux cgroup headers, and kernfs for filesystem representation. It also integrates with procfs, sysfs, BPF cgroup lifetime/storage, PSI, freezer, rstat, scheduler accounting, PID and cgroup namespaces, cpusets, socket cgroup data, percpu references, RCU, idr, workqueues, and tracepoints.

Controller-specific behavior enters through `struct cgroup_subsys` callbacks and cftype arrays. The file never implements controller policy itself except for generic core files such as `cgroup.procs`, `cgroup.threads`, `cgroup.subtree_control`, `cgroup.type`, freezer, pressure, kill, and hierarchy limit files.

## Integration Points

- Filesystem integration: registers `cgroup_fs_type`, `cgroup2_fs_type`, and optional cpuset compatibility fs type.
- Controller integration: subsystems provide `css_alloc`, `css_free`, `css_online`, `css_offline`, attach/fork callbacks, stats callbacks, and cftypes consumed here.
- Task lifecycle integration: called from process fork, exit, dead-task, and free paths to maintain task membership and controller callbacks.
- Namespace integration: cgroup namespace roots affect path rendering, mount root selection, delegation boundaries, and id/path lookup visibility.
- User ABI integration: implements `/proc/<pid>/cgroup`, `/proc/cgroups`, sysfs `kernel/cgroup/{delegate,features}`, and the generic cgroup v2 interface files.

## Risks

- Lock ordering is critical. Many paths combine `cgroup_mutex`, `css_set_lock`, cpus read locks, and threadgroup rwsems; changing order can deadlock fork, migration, hotplug, and removal paths.
- css teardown is intentionally asynchronous and multi-stage. Prematurely clearing kernfs backpointers, freeing css memory, or offlining before `css_tryget_online()` is globally blocked can introduce use-after-free or stale online references.
- Migration has an all-or-nothing commit boundary. New failures after the task-list move would violate controller callback expectations and leave css-set accounting inconsistent.
- Default hierarchy controller propagation must preserve no-internal-process and threaded-domain constraints. Incorrect mask propagation can expose controllers on invalid domains or leave tasks attached to stale effective csses.
- Namespace delegation checks rely on open-file credentials and root cgroup visibility. Loosening those checks can create inherited-fd or namespace boundary write bugs.
- Workqueue separation for offline, release, and free stages is deliberate to avoid destruction deadlocks; merging queues or increasing dependency cycles is risky.

## Test and Build Signals

- Compile coverage should include `CONFIG_CGROUPS`, cgroup v1 and v2, `CONFIG_CPUSETS_V1`, `CONFIG_CGROUP_BPF`, `CONFIG_PSI`, `CONFIG_CGROUP_SCHED`, `CONFIG_SOCK_CGROUP_DATA`, `CONFIG_SYSFS`, and `CONFIG_PREEMPT_RT` combinations because the file has substantial conditional behavior.
- Runtime smoke signals include mounting cgroup2, toggling `cgroup.subtree_control`, creating/removing nested cgroups, moving tasks through `cgroup.procs` and `cgroup.threads`, using `CLONE_INTO_CGROUP`, reading `/proc/<pid>/cgroup`, and verifying cgroup namespace path remapping.
- Destruction tests should exercise rmdir of empty cgroups, rmdir with exiting tasks, rapid controller enable/disable, repeated mount/unmount of legacy hierarchies, and pressure/freezer/kill files.
- Lockdep, KASAN, RCU stall detection, and refcount debugging are high-value signals because correctness depends on RCU traversal, percpu refs, css-set refcounts, and async teardown.

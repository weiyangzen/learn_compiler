# Research: sources/linux/kernel/cgroup/cgroup-v1.c

## Purpose

`cgroup-v1.c` implements legacy cgroup v1 behavior: v1 task attachment helpers, task transfer, pidlist-backed `tasks` and `cgroup.procs` files, base v1 control files, `/proc/cgroups` output, taskstats cgroup accounting, release-agent handling, v1 kernfs operations, v1 mount option parsing, v1 root selection/creation, remount handling, hierarchy lookup by id, and boot parameters that disable v1 controllers or alter proc visibility.

## Important APIs and Data Structures

- `cgroup_no_v1_mask`, `cgroup_no_v1_named`, and `proc_show_all` store boot-parameter policy.
- `cgroup_pidlist_destroy_wq` is a dedicated workqueue for delayed pidlist destruction.
- `release_agent_path_lock` protects `cgroup_root.release_agent_path`.
- `cgroup1_ssid_disabled()` reports whether a subsystem id is blocked for cgroup v1.
- `cgroup_attach_task_all()` attaches one task to all cgroups of another task across all roots.
- `cgroup_transfer_tasks()` moves all non-exiting tasks from one v1 cgroup to another.
- `enum cgroup_filetype` distinguishes `cgroup.procs` from `tasks`.
- `struct cgroup_pidlist` caches a sorted pid array for a cgroup, pid namespace, and file type.
- `cgroup1_base_files[]` defines v1 files: `cgroup.procs`, `cgroup.clone_children`, `cgroup.sane_behavior`, `tasks`, `notify_on_release`, and `release_agent`.
- `proc_cgroupstats_show()` renders `/proc/cgroups`.
- `cgroupstats_build()` fills `struct cgroupstats` for taskstats.
- `cgroup1_release_agent()` executes the configured userspace release helper.
- `cgroup1_fs_parameters[]`, `cgroup1_parse_param()`, `check_cgroupfs_options()`, `cgroup1_get_tree()`, and `cgroup1_reconfigure()` implement v1 mount/remount semantics.
- `cgroup1_kf_syscall_ops` binds v1 rename, option display, mkdir, rmdir, and path display callbacks into kernfs.
- `task_get_cgroup1()` finds and references a task's cgroup in a v1 hierarchy id.

## Control Flow

Task attachment through `cgroup_attach_task_all()` locks global cgroup state, takes the global attach lock, iterates all roots, finds the source task's cgroup for each root under `css_set_lock`, and attaches the target task to each matching cgroup.

Bulk transfer through `cgroup_transfer_tasks()` rejects cgroup v2 destinations, vets the target, preloads all source css_sets from the source cgroup's links, prepares destination css_sets, and then repeatedly selects one non-exiting task from the source and calls `cgroup_migrate()` until the source is empty or a migration fails. It always finalizes the migration context and releases attach/cgroup locks.

Pidlist reads start in `cgroup_pidlist_start()`. The function locks the cgroup pidlist mutex, reuses a still-live cached pidlist when possible, or calls `pidlist_array_load()` to count tasks, allocate an array, iterate tasks, collect tgids or pids, sort, remove duplicates, and store the array in a namespace/type keyed `struct cgroup_pidlist`. The seq position is a pid value, so restart uses binary search. `cgroup_pidlist_stop()` schedules delayed destruction; cgroup teardown calls `cgroup1_pidlist_destroy_all()` and flushes the pidlist destroy workqueue.

Writes to `cgroup.procs` and `tasks` go through `__cgroup1_procs_write()`. It locks the live cgroup from kernfs, parses and locks the target task through the shared procs-write helper, checks permissions using the file opener's credentials against the target task's uid/suid or root, attaches either the whole thread group or one task, then releases the write and kernfs locks.

Release-agent flow starts with `notify_on_release` and cgroup population checks in `cgroup1_check_for_release()`. Work execution copies the configured release-agent path under a spinlock, computes the cgroup path in the initial cgroup namespace, and calls `call_usermodehelper()` with a minimal environment.

Mount flow parses parameters with `cgroup1_parse_param()`, normalizes and validates them in `check_cgroupfs_options()`, and then `cgroup1_get_tree()` checks `CAP_SYS_ADMIN` in the cgroup namespace, drains offline state, finds or creates an eligible root through `cgroup1_root_to_use()`, and delegates to `cgroup_do_get_tree()`. Busy dying roots return a positive restart signal, sleep briefly, and restart the syscall. Remount uses `cgroup1_reconfigure()` to validate options, reject incompatible flag/name changes, require an unpopulated hierarchy, rebind added/removed subsystems, and update the release agent.

## Dependencies

This file includes `cgroup-internal.h` and depends on cgroup core functions for root iteration, locking, migration, attach operations, root setup, subsystem rebinding, kernfs path display, and namespace-aware paths. It also depends on kernfs, seq_file, pid namespaces, task iteration, sorting, vmalloc-backed allocation helpers, fs parser APIs, taskstats/cgroupstats, usermode helper execution, tracepoints, and boot-time `__setup()` parsing.

Security-sensitive paths depend on `ns_capable()`, `capable()`, and `file_ns_capable()` from the capability layer, plus credential helpers such as `get_task_cred()` and uid comparison.

## Integration Points

`cgroup1_base_files[]` integrates this implementation with the cgroup file interface. `cgroup1_kf_syscall_ops` integrates v1-specific rename and mount option display with kernfs while reusing shared cgroup mkdir/rmdir/path operations.

`cgroup1_parse_param()`, `cgroup1_get_tree()`, and `cgroup1_reconfigure()` are called by the cgroup filesystem mount path through declarations in `cgroup-internal.h`. `/proc/cgroups` and taskstats integrate through `proc_cgroupstats_show()` and `cgroupstats_build()`. Boot command line integration is provided by `cgroup_no_v1=` and `cgroup_v1_proc=` setup handlers.

The release-agent path integrates with userspace by executing a configured helper, while task movement paths integrate with shared migration machinery and cgroup trace events.

## Risks

- Pidlist caching trades correctness freshness for atomic sorted reads. Races with task changes can omit newly added tasks, and the code treats that as equivalent to changes after the read snapshot.
- The pidlist lifecycle is delicate: delayed destruction, mutex protection, namespace references, and cgroup teardown flushing must stay coordinated.
- Release agents run with broad privilege context; setting the path is restricted to the initial user namespace with `CAP_SYS_ADMIN`, and weakening that check would be dangerous.
- Mount option compatibility is complex. Incorrect validation can create ambiguous named hierarchies, bind disabled controllers, or allow deprecated remount changes on populated hierarchies.
- `cgroup_transfer_tasks()` migrates one task at a time and can fail mid-flow if a controller `can_attach()` path rejects a task.
- Rename intentionally forbids moving directories and rejects newlines; relaxing either affects `/proc/<pid>/cgroup` parsing and hierarchy assumptions.

## Test and Build Signals

- Build coverage should include cgroup v1, cpuset, optional controllers, and configurations that disable selected v1 controllers.
- Runtime tests should cover v1 mounts with `all`, `none`, named hierarchies, individual subsystem names, `release_agent`, `noprefix`, `clone_children`, `xattr`, and `favordynmods` options.
- Remount tests should verify flag/name mismatch rejection, populated hierarchy `-EBUSY`, release-agent update permission, and subsystem rebinding behavior.
- File tests should read `tasks` and `cgroup.procs` across large thread groups and pid namespaces, write task ids with valid and invalid opener credentials, and destroy cgroups while pidlists are pending.
- Release-agent tests should verify `notify_on_release` scheduling only for empty, online, non-dead cgroups and confirm empty release-agent paths are no-ops.
- Boot-parameter tests should cover `cgroup_no_v1=all`, `cgroup_no_v1=named`, individual controller names, and `cgroup_v1_proc=` parsing.

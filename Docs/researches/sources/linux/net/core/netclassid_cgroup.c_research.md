# Research: sources/linux/net/core/netclassid_cgroup.c

## Purpose

`netclassid_cgroup.c` implements the legacy `net_cls` cgroup subsystem. It stores a per-cgroup classid used by socket cgroup metadata so traffic classifiers can identify packets by the cgroup of the owning task.

## Important APIs/Data Structures

- `struct cgroup_cls_state` is the subsystem state type reached from a `struct cgroup_subsys_state`.
- `task_cls_state()` returns a task's `net_cls` state under an RCU-protected access check and is exported to other networking/classifier code.
- `cgrp_css_alloc()`, `cgrp_css_online()`, and `cgrp_css_free()` allocate, inherit, and free cgroup classid state.
- `struct update_classid_context` carries a target classid and descriptor-iteration batch counter.
- `update_classid_sock()` updates a socket's `sk_cgrp_data` classid when iterating a task's file descriptors.
- `ss_files[]` exposes the legacy `classid` cgroup file.
- `net_cls_cgrp_subsys` registers the subsystem callbacks.

## Control Flow

New cgroups allocate zeroed classid state. When a cgroup goes online, it inherits the parent classid if a parent exists. Writes to the `classid` file update the cgroup state and then iterate all tasks in that cgroup, updating sockets owned by thread-group leaders.

Task attachment uses `cgrp_attach()` to apply the destination cgroup's classid to existing sockets. The descriptor traversal releases and reacquires task file locking in batches of 1000 descriptors through `iterate_fd()` return values, avoiding long stalls for tasks with many open files.

## Dependencies

The file depends on cgroup core APIs, task iteration, fdtable iteration, scheduler task helpers, `sock_from_file()`, and `sock_cgroup_set_classid()`. It uses `net_cls_cgrp_id` and `struct cgroup_cls_state` from classifier cgroup headers.

## Integration Points

Traffic-control classifiers read classid state through `task_cls_state()` and socket cgroup data. Cgroupfs users write the `classid` file to set classification metadata. Socket creation paths pick up the current task's classid elsewhere; this file handles migration and updates for already-open sockets.

## Risks

The subsystem is legacy cgroup behavior and relies on updating existing sockets by walking file descriptors. Non-leader threads are skipped intentionally, so correctness depends on shared file tables in thread groups. Large descriptor tables can still be expensive despite batching. The classid is truncated to `u32` on write, and callers must hold the appropriate RCU context when using `task_cls_state()`.

## Test/Build Signals

Build coverage requires cgroup and networking classifier support. Runtime checks include creating a `net_cls` cgroup, writing `classid`, moving a task with open sockets into the cgroup, and verifying socket classification metadata changes. Stress tests with many descriptors exercise the batching path and `cond_resched()` behavior.

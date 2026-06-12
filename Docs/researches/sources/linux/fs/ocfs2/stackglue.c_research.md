# Research: sources/linux/fs/ocfs2/stackglue.c

## Purpose
This file provides OCFS2's cluster-stack abstraction layer. It tracks available stack plugins, selects and pins one active stack, exposes generic OCFS2 DLM entry points, manages cluster connection lifetime, and publishes cluster-stack configuration through sysfs and sysctl.

## Important APIs and Data Structures
`ocfs2_stack_glue_register()` and `ocfs2_stack_glue_unregister()` manage `struct ocfs2_stack_plugin` instances on `ocfs2_stack_list`. `active_stack` points to the currently selected stack and is protected by `ocfs2_stack_lock`; `sp_count` pins the module while connections exist. Exported filesystem-facing APIs include `ocfs2_cluster_connect()`, `ocfs2_cluster_connect_agnostic()`, `ocfs2_cluster_disconnect()`, `ocfs2_cluster_hangup()`, `ocfs2_cluster_this_node()`, `ocfs2_dlm_lock()`, `ocfs2_dlm_unlock()`, LVB/status helpers, and POSIX-lock helpers. Sysfs attributes expose `max_locking_protocol`, loaded plugins, active plugin, selected `cluster_stack`, and DLM recovery support.

## Control Flow
Initialization sets the default stack label to `o2cb`, registers `/proc/sys/fs/ocfs2/nm/hb_ctl_path`, and creates `/sys/fs/ocfs2`. When OCFS2 connects, `ocfs2_cluster_connect()` validates group/protocol data, allocates an `ocfs2_cluster_connection`, copies the group and cluster names, gets the proper stack driver, and calls the plugin `connect()` operation. Stack selection maps an empty or classic label to the `o2cb` plugin and any other valid label to the `user` plugin; missing plugins are requested with `request_module()`. Disconnect calls the plugin operation, frees the connection, and drops the module reference unless a later hangup will do it. DLM helper calls simply delegate to the active stack's operations after checking or setting the lock status block's connection pointer.

## Dependencies
The file depends on `ocfs2_fs.h` for stack-label constants, `stackglue.h` for plugin and connection contracts, Linux module loading, spinlocks, list management, sysfs/ksets, sysctl registration, and usermode helper execution. It expects plugins such as `ocfs2_stack_o2cb` or `ocfs2_stack_user` to implement the operation table.

## Integration Points
OCFS2 mount and DLM glue call the exported cluster and DLM functions instead of binding directly to a cluster implementation. Stack plugins register themselves here and receive per-filesystem connection requests. `/sys/fs/ocfs2/cluster_stack` lets administrators select the stack before any stack is active, while `/proc/sys/fs/ocfs2/nm/hb_ctl_path` controls the helper invoked by `ocfs2_cluster_hangup()`. `ocfs2_kset` is exported so mounted devices can create per-device sysfs children.

## Risks
Only one active stack can be used at a time; attempts to mount with a different stack while `active_stack` is pinned fail with `-EBUSY`. The locking protocol maximum can only be set once, enforced by `BUG_ON()` if a different value appears later. `ocfs2_dlm_lock()` assumes an active stack and stable `lksb_conn` ownership. `ocfs2_cluster_hangup()` runs a configured usermode helper and then drops the deferred stack reference, so missed hangups can leak the active stack pin while unexpected helper path changes can break unmount cleanup. Sysfs `cluster_stack` accepts only exact-length labels and rejects changes while a stack is active.

## Test and Build Signals
Build coverage requires module loading, sysfs, sysctl, and OCFS2 stack plugin symbols. Runtime signals include `/sys/fs/ocfs2` creation, `cluster_stack` defaulting to `o2cb`, plugin registration appearing in `loaded_cluster_plugins`, active stack pinning during mount, `request_module("ocfs2_stack_%s")` loading missing plugins, and clean module reference release on disconnect or hangup. Failure tests should cover invalid stack labels, mismatched protocol versions, different stack selection while mounted, absent plugin modules, and helper failures from `hb_ctl_path`.

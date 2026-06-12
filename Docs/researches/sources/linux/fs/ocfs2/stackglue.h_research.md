# Research: sources/linux/fs/ocfs2/stackglue.h

## Purpose
This header defines the public contract between OCFS2 core filesystem code, the stackglue layer, and cluster stack plugins. It hides stack-specific DLM lock status formats behind shared OCFS2 connection, lock, protocol, and operation structures.

## Important APIs and Data Structures
`struct ocfs2_protocol_version` carries major/minor compatibility. `struct ocfs2_dlm_lksb` is a union large enough for o2dlm and fsdlm lock status blocks plus LVB storage and a back-pointer to `struct ocfs2_cluster_connection`. `struct ocfs2_locking_protocol` stores AST, BAST, unlock-AST callbacks and the maximum supported protocol. `struct ocfs2_cluster_connection` carries group name, cluster name, negotiated protocol, recovery callback, lockspace pointer, and plugin-private data. `struct ocfs2_stack_operations` is the plugin vtable for connect/disconnect, local node lookup, DLM lock/unlock/status/LVB operations, optional POSIX locks, and optional debug dumping. `struct ocfs2_stack_plugin` names a plugin and carries its module owner, count, list node, and maximum protocol.

## Control Flow
The filesystem calls `ocfs2_cluster_connect()` or `ocfs2_cluster_connect_agnostic()` with a locking protocol and recovery callback. After connection, callers use `ocfs2_dlm_lock()`, `ocfs2_dlm_unlock()`, lock-status/LVB helpers, `ocfs2_plock()`, and `ocfs2_cluster_this_node()`; stackglue routes those calls through the active plugin's operation table. Plugins call `ocfs2_stack_glue_register()` during module init and unregister during module exit. `ocfs2_stack_glue_set_max_proto_version()` publishes the filesystem's maximum inter-node locking protocol before mounts rely on it.

## Dependencies
The header depends on Linux types, lists, module ownership through implementation users, DLM constants, the OCFS2 in-tree DLM API, and public `linux/dlm.h` for fsdlm status structures. It forward-declares file-lock types for optional plock support and exposes `ocfs2_kset` for sysfs integration.

## Integration Points
`stackglue.c` implements the exported functions declared here, while stack plugin files fill `struct ocfs2_stack_operations` and register `struct ocfs2_stack_plugin`. OCFS2 DLM glue embeds `struct ocfs2_dlm_lksb` in lock resources and supplies `struct ocfs2_locking_protocol` callbacks so stack-specific ASTs can re-enter filesystem lock state machines. Mount code uses connection APIs to attach a filesystem instance to a cluster lockspace.

## Risks
The lock status union assumes the header's shadowed constants (`GROUP_NAME_MAX`, `CLUSTER_NAME_MAX`, `DLM_LKF_LOCAL`) remain compatible with external DLM definitions. Filesystem code must not inspect the stack-specific lock status union directly; it must use helper APIs. Plugin `disconnect()` must not return until it will no longer reference the connection, because stackglue frees it afterward. Optional `plock` support must be tested with `ocfs2_stack_supports_plocks()` before use.

## Test and Build Signals
Build signals include successful compilation of both o2cb and userspace stack plugins against the same operation signatures and LVB union layout. Runtime signals include correct protocol negotiation, AST/BAST callbacks reaching OCFS2 lock resources, recovery callbacks receiving node numbers, and plock callers gracefully handling `-EOPNOTSUPP` when a stack lacks the optional callback.

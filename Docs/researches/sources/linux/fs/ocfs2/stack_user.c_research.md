# Research: sources/linux/fs/ocfs2/stack_user.c

## Purpose
This file implements the OCFS2 cluster stack plugin named `user`, which connects OCFS2 to the kernel `fs/dlm` lockspace and, when needed, to a userspace control daemon through `/dev/ocfs2_control`. It translates OCFS2 stackglue operations into `dlm_lock()`, `dlm_unlock()`, `dlm_posix_*()` calls, negotiates locking protocol versions, and delivers node-down recovery callbacks to mounted filesystems.

## Important APIs and Data Structures
The plugin exports itself through `ocfs2_user_plugin` and `ocfs2_user_plugin_ops`, with operation callbacks for connect, disconnect, local node lookup, DLM locking, LVB access, plocks, and debug dumping. `struct ocfs2_live_connection` tracks one mounted lockspace, its connection pointer, control mode (`WITH_CONTROLD` or `NO_CONTROLD`), fsdlm slot state, version lock LVB, completion, and waitqueue. `struct ocfs2_control_private` tracks per-open miscdevice handshake state, local node number, and negotiated protocol. The text control protocol uses fixed-width `SETN`, `SETV`, and `DOWN` message structs wrapped by `union ocfs2_control_message`.

## Control Flow
Module initialization registers the miscdevice and then registers the `user` stack plugin with stackglue. A userspace control client opens `/dev/ocfs2_control`, reads `T01\n`, writes the selected protocol tag, then sends `SETN` and `SETV`; once both node number and protocol are globally installed, `DOWN` messages can call the matching mounted connection's recovery handler. In `user_cluster_connect()`, OCFS2 creates a DLM lockspace, attaches a live connection, negotiates protocol either via the control daemon path or via the `version_lock` LVB path, waits for fsdlm slot recovery to identify the local node in no-controld mode, and compares the filesystem requested protocol with the running one. Lock requests ensure an embedded LVB pointer exists, then call fsdlm with AST and BAST wrappers that dispatch back to OCFS2's locking protocol callbacks.

## Dependencies
The file depends on `stackglue.h`, kernel miscdevice/file operations, mutex/list/refcount-style lifetime rules, userspace copy helpers, reboot emergency handling, `fs/dlm` lockspaces, DLM LVB semantics, DLM slot recovery callbacks, and DLM POSIX locking support from `linux/dlm_plock.h`. It relies on stackglue to register and pin the plugin and on OCFS2 DLM glue to consume the generic lock callbacks.

## Integration Points
Stackglue calls `user_cluster_connect()`, `user_cluster_disconnect()`, `user_cluster_this_node()`, and the DLM wrapper callbacks through `struct ocfs2_stack_operations`. The miscdevice is used by ocfs2-tools or dlm_controld-like userspace components to publish local node/protocol state and node-down notifications. The fsdlm recovery callbacks call `conn->cc_recovery_handler()`, which is supplied by the mounted filesystem. Protocol compatibility is coordinated with `/sys/fs/ocfs2/max_locking_protocol` through the stack plugin's `sp_max_proto` value.

## Risks
The control protocol is intentionally rigid: each write must contain exactly one fixed-size command, so userspace framing or version mismatches lead to `-EINVAL`. Releasing the last valid control device while live controlled connections remain triggers `emergency_restart()`, making daemon lifetime critical. The global `running_proto` and node number are shared across live mounts, so incompatible `SETV` or `SETN` attempts are rejected. Version negotiation depends on a DLM LVB lock named `version_lock`; failures or stale LVB contents can block mounting. The connection list is guarded by `ocfs2_control_lock`, and violating the attach/drop ordering can expose stale connection pointers.

## Test and Build Signals
Build coverage requires OCFS2, `fs/dlm`, miscdevice support, and `CONFIG_DLM` style APIs. Runtime signals include successful creation of `/dev/ocfs2_control`, successful plugin registration log messages, mounts progressing after `SETN`/`SETV`, correct `DOWN` delivery to recovery, successful no-controld lockspace slot discovery, and functional DLM locks with valid LVB pointers. Negative tests should cover malformed control messages, protocol minor/major mismatches, missing daemon for controlled connections, duplicate lockspace creation, and plock command dispatch.

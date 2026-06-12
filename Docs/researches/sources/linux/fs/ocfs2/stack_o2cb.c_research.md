# Research: sources/linux/fs/ocfs2/stack_o2cb.c

## Purpose
`stack_o2cb.c` implements the OCFS2 stackglue plugin for the classic o2cb cluster stack. It adapts OCFS2's generic cluster/DLM operations to o2dlm APIs, checks cluster readiness, registers eviction callbacks, maps DLM modes/flags/statuses, and registers the plugin as `"o2cb"`.

## Important APIs/Data Structures
- `struct o2dlm_private`: stores the o2dlm eviction callback object for one cluster connection.
- `o2cb_stack_ops`: `ocfs2_stack_operations` implementation with connect, disconnect, this-node, lock, unlock, lock-status, LVB, and debug callbacks.
- `o2cb_stack`: `ocfs2_stack_plugin` named `"o2cb"`.
- `mode_to_o2dlm()` and `flags_to_o2dlm()`: translate stackglue DLM modes and lock flags to o2dlm values.
- `status_map` and `dlm_status_to_errno()`: translate `enum dlm_status` into Linux errno values with special values expected by dlmglue.
- AST wrappers: `o2dlm_lock_ast_wrapper()`, `o2dlm_blocking_ast_wrapper()`, and `o2dlm_unlock_ast_wrapper()`.
- Cluster lifecycle functions: `o2cb_cluster_check()`, `o2cb_cluster_connect()`, `o2cb_cluster_disconnect()`, and `o2cb_cluster_this_node()`.

## Control Flow
At module initialization, `o2cb_stack_init()` registers the plugin with stackglue. Exit unregisters it.

Connection begins in `o2cb_cluster_connect()`. It validates the connection and protocol pointers, runs `o2cb_cluster_check()` to ensure the local node is configured, heartbeating, and connected over o2net to all heartbeating nodes, allocates private callback storage, sets up an eviction callback, computes a DLM domain key from the connection name with CRC32, registers the DLM domain, records negotiated protocol version and lockspace, and registers eviction handling.

`o2cb_cluster_check()` loops up to `O2CB_MAP_STABILIZE_COUNT` times, comparing heartbeat and network node bitmaps once per second. It forces the local node into the network map for comparison and reports missing network connections by node number if the maps never converge.

Locking operations translate modes and flags, then call `dlmlock()` or `dlmunlock()`. AST wrappers convert o2dlm callbacks back into stackglue protocol callbacks. Unlock AST handling intentionally ignores `DLM_CANCELGRANT` because the lock AST will handle the grant that raced with cancel.

Disconnect unregisters eviction callbacks, frees private state, unregisters the DLM domain, and clears the lockspace. Eviction callbacks report the evicted node and call the OCFS2 recovery handler.

## Dependencies
This file depends on cluster nodemanager, heartbeat, o2net TCP state, o2dlm, stackglue, CRC32, module infrastructure, and masklog. Compile-time assertions ensure stackglue DLM lock mode constants match o2dlm lock mode constants.

## Integration Points
- Registers with `ocfs2_stack_glue_register()` as the `"o2cb"` stack plugin.
- Provides all DLM operations used by OCFS2 dlmglue when the classic stack is selected.
- Calls `conn->cc_recovery_handler()` when o2dlm evicts a node.
- Supplies LVB access and lock-status translation to upper OCFS2 cluster locking code.

## Risks
- `status_map` values must remain unique for statuses with special dlmglue meaning; accidental remapping can break trylock, cancel, or cancel-after-grant handling.
- Cluster readiness checking is explicitly racy, though intended to provide clearer diagnostics before DLM domain registration.
- The code assumes o2dlm always has a valid LVB and returns true unconditionally in `o2cb_dlm_lvb_valid()`.
- Disconnect assumes private state and lockspace were fully initialized by a successful connect.

## Test/Build Signals
- Compile-time `#error` checks catch lock mode mismatch between stackglue and o2dlm.
- Build signals include `ocfs2_stack_operations` signature compatibility and module init/exit registration.
- Runtime tests should cover unconfigured node, heartbeat not started, network map mismatch, successful connect/disconnect, lock/unlock callbacks, cancel-after-grant behavior, LVB access, and eviction-triggered recovery callback.

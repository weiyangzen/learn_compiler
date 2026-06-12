# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_debugfs.c

## Purpose
This file implements debugfs visibility for the usNIC driver. It exposes build information and per-flow diagnostics under the driver debugfs root.

## Important APIs/Data Structures
Public APIs are `usnic_debugfs_init`, `usnic_debugfs_exit`, `usnic_debugfs_flow_add`, and `usnic_debugfs_flow_remove`. Static dentries `debugfs_root` and `flows_dentry` anchor the tree. Flow files use `struct usnic_ib_qp_grp_flow` as private data.

## Control Flow
Initialization creates a root directory named by `DRV_NAME`, a `flows` subdirectory, and a read-only `build-info` file. Flow add names a file by firmware flow ID and creates a read-only debugfs file. Reading a flow file locks the QP group, prints QP group ID and transport, then adds either custom RoCE port or UDP socket address details. Exit removes the tree recursively.

## Dependencies
It depends on debugfs, usNIC identity/logging headers, QP group structures, and transport helpers for formatting transport names/socket addresses.

## Integration Points
QP group flow creation/removal calls into this file so debugfs mirrors active filters. Module init/exit in `usnic_ib_main.c` creates and removes the debugfs tree.

## Risks
Debugfs entries hold raw pointers to flow objects, so add/remove ordering must match flow lifetime. The read path uses `count` as local buffer budget; very small reads can truncate output but should remain safe through `scnprintf` and `simple_read_from_buffer`.

## Test/Build Signals
Build signal is availability of `CONFIG_DEBUG_FS` helpers. Runtime signals are the presence of `/sys/kernel/debug/usnic_verbs/build-info` and per-flow files appearing/disappearing with QP group lifecycle.

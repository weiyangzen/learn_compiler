# Research: sources/linux/net/hsr/hsr_debugfs.c

## Purpose
Implements debugfs support for HSR/PRP node table inspection.

## Important APIs/Data Structures
- Global `hsr_debugfs_root_dir` stores the `/sys/kernel/debug/hsr` root dentry.
- `hsr_node_table_show()` formats node database entries with MAC addresses, receive timestamps, address-B port, and PRP SAN/DAN or HSR DAN status.
- `DEFINE_SHOW_ATTRIBUTE(hsr_node_table)` creates seq-file operations.
- Public helpers create, rename, and remove debugfs entries.

## Control Flow
`hsr_debugfs_create_root()` creates the global root. `hsr_debugfs_init()` creates a per-device directory and a read-only `node_table` file bound to `struct hsr_priv`. Reads invoke `hsr_node_table_show()`, which walks `priv->node_db` under RCU and skips the self node. Rename updates the per-device directory on netdev rename. Termination removes per-device debugfs recursively, and root removal deletes the global root.

## Dependencies
- Debugfs and seq-file infrastructure.
- HSR node structures and helpers from `hsr_main.h` and `hsr_framereg.h`.
- RCU-protected node database traversal.

## Integration Points
- `hsr_dev_finalize()` initializes per-device debugfs.
- `hsr_netdev_notify()` calls `hsr_debugfs_rename()` on master rename.
- `hsr_exit()` removes the root.

## Risks
- Debug output reads RCU-protected nodes; fields printed must remain safe for lockless observation.
- Creation failures are logged but non-fatal, so tooling must tolerate absent debugfs files.
- Root creation is not shown in the listed `hsr_main.c` init path, so another integration path may be required when DEBUG_FS is enabled.

## Test/Build Signals
- Built only through `hsr-$(CONFIG_DEBUG_FS)`.
- No file-local tests are present; manual signal is presence and readability of `debugfs/hsr/<dev>/node_table`.

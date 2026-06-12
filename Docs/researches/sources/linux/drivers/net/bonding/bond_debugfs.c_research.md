# Research: sources/linux/drivers/net/bonding/bond_debugfs.c

## Purpose
Debugfs support for the bonding driver. When debugfs is enabled and network namespaces are not enabled, it creates a bonding debugfs hierarchy and exposes ALB receive-load-balancing hash-table state for each bond.

## Important APIs/data structures
Public functions are `bond_debug_register()`, `bond_debug_unregister()`, `bond_debug_reregister()`, `bond_create_debugfs()`, and `bond_destroy_debugfs()`. The main show callback is `bond_debug_rlb_hash_show()`, backed by `DEFINE_SHOW_ATTRIBUTE(bond_debug_rlb_hash)`. It reads `struct bonding`, `struct alb_bond_info`, and `struct rlb_client_info` data, including `rx_hashtbl_used_head`, `used_next`, source/destination IPs, destination MAC, and assigned slave.

## Control flow
With `CONFIG_DEBUG_FS` and without `CONFIG_NET_NS`, module-level setup creates `/sys/kernel/debug/bonding`. Each bond registration creates a directory named after the bond device and adds a read-only `rlb_hash_table` file. Reading the file returns nothing for non-ALB bonds; for ALB bonds it locks `bond->mode_lock`, walks the used RLB hash list, prints client entries and slave names, then unlocks. Reregister attempts to rename the debugfs directory when the bond device name changes, and falls back to unregistering if rename fails. The `#else` branch provides no-op stubs when debugfs support is unavailable.

## Dependencies
The file depends on bonding and ALB headers, debugfs, seq_file, netdevice, and module/device headers. It is conditionally compiled around `CONFIG_DEBUG_FS` and `CONFIG_NET_NS`.

## Integration points
Bonding lifecycle code calls the register/unregister/reregister helpers for individual bonds and create/destroy helpers for global debugfs setup. The displayed RLB data is produced by `bond_alb.c`, making this file an observability layer for ALB/RLB internals.

## Risks
The useful implementation is disabled when network namespaces are enabled, so observability differs by kernel configuration. The show path must hold `mode_lock` while walking ALB hash lists to avoid concurrent updates. Debugfs creation failures are non-fatal, and reregister failure removes the old directory instead of recreating a new one in this function.

## Test/build signals
Build signals are conditional: with `CONFIG_DEBUG_FS && !CONFIG_NET_NS`, debugfs and seq_file code is active; otherwise only stubs compile. Runtime signals are the presence of the `bonding` debugfs root, per-bond directories, and readable `rlb_hash_table` output for ALB bonds. There are no in-file tests.

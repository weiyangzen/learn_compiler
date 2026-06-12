# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/mpfs.c

## Purpose
This file implements MPFS, the mlx5 hardware L2 table manager for MAC address based filtering. It maintains a software hash of MAC addresses, allocates hardware table indices, programs firmware L2 entries, and supports enable/disable replay of entries.

## Important APIs/Data Structures
Public functions are `mlx5_mpfs_init`, `mlx5_mpfs_cleanup`, `mlx5_mpfs_add_mac`, `mlx5_mpfs_del_mac`, `mlx5_mpfs_enable`, and `mlx5_mpfs_disable`. `struct mlx5_mpfs` holds the hash buckets, mutex, enabled flag, table size, and allocation bitmap. `struct l2table_node` extends `struct l2addr_node` with a hardware index and reference count.

## Control Flow
Initialization only creates MPFS state for eswitch managers with a useful L2 table size. Adding a MAC locks the MPFS mutex, increments the refcount if the MAC is already present, otherwise allocates a hash node, reserves a bitmap index if MPFS is enabled, sends `SET_L2_TABLE_ENTRY`, and records the index. Deleting decrements the refcount and, on last user, sends delete, frees the index, and removes the hash node.

Enable walks all remembered MACs, allocates hardware indices, and programs each entry. Disable walks entries, deletes programmed indices, clears bitmap bits, sets indices to -1, and marks the table disabled.

## Dependencies
The file uses firmware commands `SET_L2_TABLE_ENTRY` and `DELETE_L2_TABLE_ENTRY`, mlx5 capabilities (`log_max_l2_table`, eswitch-manager checks), MPFS hash helpers from `mpfs.h`, kernel bitmaps, mutexes, and Ethernet address helpers.

## Integration Points
Core initialization calls `mlx5_mpfs_init`/cleanup during mlx5 one-time setup. Ethernet and eswitch users add and remove MAC filters through the exported add/delete symbols. Enable/disable lets higher-level eswitch or mode transitions replay software state into hardware.

## Risks
The hash and bitmap must stay synchronized across command failures; add has explicit unwind for firmware and allocation failures. `mlx5_mpfs_del_mac` ignores the return value from the delete firmware command, so hardware cleanup errors are not surfaced. Enable can partially program entries and leave earlier entries active if a later entry fails. Cleanup warns if users leaked hash entries.

## Test/Build Signals
Build with `CONFIG_MLX5_MPFS`. Test add/delete reference counting for duplicate MACs, table-full `-ENOSPC`, firmware command failure unwind, enable after disabled state, disable cleanup, and non-eswitch-manager no-op behavior.

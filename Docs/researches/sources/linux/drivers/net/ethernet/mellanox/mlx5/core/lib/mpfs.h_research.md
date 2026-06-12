# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/mpfs.h

## Purpose
This header exposes MPFS lifecycle APIs and defines simple MAC-address hash helpers used by the MPFS implementation and compatible L2 hash users.

## Important APIs/Data Structures
`struct l2addr_node` contains an hlist node and an Ethernet address. `MLX5_L2_ADDR_HASH_SIZE` creates 256 buckets and `MLX5_L2_ADDR_HASH` indexes by the last MAC octet. Macros `mlx5_mpfs_foreach`, `for_each_l2hash_node`, `l2addr_hash_find`, `l2addr_hash_add`, and `l2addr_hash_del` provide typed traversal, lookup, allocation, and deletion helpers.

The MPFS API is `mlx5_mpfs_init`, `mlx5_mpfs_cleanup`, `mlx5_mpfs_enable`, and `mlx5_mpfs_disable`, with no-op fallbacks when `CONFIG_MLX5_MPFS` is disabled.

## Control Flow
The macros are inline control constructs: find scans one bucket for `ether_addr_equal`, add allocates a containing type with `kzalloc_obj`, copies the MAC, and inserts at bucket head, and delete removes from hlist and frees. Build-time guards switch between real implementation calls and stubs.

## Dependencies
The header depends on Ethernet address definitions, mlx5 device types, kernel hlist primitives, and the `CONFIG_MLX5_MPFS` symbol.

## Integration Points
`mpfs.c` uses these helpers to manage its software MAC table. Other mlx5 code can compile against the MPFS API regardless of MPFS configuration because of the stubs.

## Risks
Hashing only on the last octet is simple but can concentrate collisions. The add/delete macros allocate/free the containing type, so callers must not use stack nodes or separately owned memory with them. The no-op `mlx5_mpfs_enable` stub returns zero while the real implementation returns `-ENODEV` when state is absent, so callers should handle both configurations carefully.

## Test/Build Signals
Build both with and without `CONFIG_MLX5_MPFS`. Unit-style coverage can exercise hash collision lookup, duplicate add behavior in `mpfs.c`, and safe traversal while deleting entries.

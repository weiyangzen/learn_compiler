# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/gid.c

## Purpose
Manages reserved RoCE GID table slots and programs RoCE address entries into mlx5 firmware.

## Important APIs/Data Structures
Public functions initialize/cleanup reserved GID tracking, reserve/unreserve a count, allocate/free a reserved GID index via IDA, report reserved count, and set a RoCE GID entry. State is stored in `dev->roce.reserved_gids`, including an IDA, start index, and count.

## Control Flow
Initialization sets the reserved range start to the end of the firmware RoCE address table. Reserving moves the start downward and increases count, bounded by table size and `MLX5_MAX_RESERVED_GIDS`. Allocation uses `ida_alloc_range()` over the reserved range. Programming a GID builds a `SET_ROCE_ADDRESS` command with optional VLAN, MAC, L3 address, RoCE version/type, optional VHCA port number, and target index.

## Dependencies
Depends on mlx5 RoCE and general capabilities, IDA allocation, Ethernet address helpers, and mlx5 command execution for `set_roce_address`.

## Integration Points
Used by RoCE/RDMA parts of mlx5 to carve out GID indices for driver-managed use and program or clear RoCE address table entries.

## Risks
Reserve/unreserve operations do not use an explicit lock in this file, so callers must serialize lifecycle changes. Cleanup warns if reserved IDA entries remain. `mlx5_core_roce_gid_set()` rejects non-Ethernet ports and assumes provided `gid`/`mac` pointers are valid when setting an entry. Unreserve warns but still adjusts counters even if count is too large.

## Test/Build Signals
Test reservation exhaustion, maximum reserved GIDs, allocation/free within the reserved range, cleanup leak warning, RoCE address programming for VLAN and non-VLAN entries, clearing entries with NULL GID, and multi-VHCA port number programming.

# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_port_range.c

## Purpose
This file manages hardware L4 port range registers used by ACL flower port-range matches. It creates, deduplicates, refcounts, programs, and destroys PPRR entries and reports occupancy through devlink.

## Important APIs/Data Structures
- Public APIs: `mlxsw_sp_port_range_reg_get()`, `mlxsw_sp_port_range_reg_put()`, `mlxsw_sp_port_range_init()`, and `mlxsw_sp_port_range_fini()`.
- `struct mlxsw_sp_port_range_reg` holds the source/destination range, refcount, and hardware index.
- `struct mlxsw_sp_port_range_core` owns an xarray of registers, ID allocation limits, and occupancy counter.
- The input `struct mlxsw_sp_port_range` contains min port, max port, and whether the range matches source ports.

## Control Flow
Initialization checks `ACL_MAX_L4_PORT_RANGE`, allocates the core, initializes an allocating xarray with max index, and registers devlink occupancy reporting. `reg_get()` first scans for an identical range and increments its refcount if found. Otherwise it allocates a new register index, writes PPRR to match IPv4/IPv6 and TCP/UDP for either source or destination range, increments occupancy, and returns the index. `reg_put()` loads by index, decrements the refcount, and destroys the register when it reaches zero.

## Dependencies
The file depends on Linux xarray, refcount, atomics, devlink resource APIs, netlink extack, and PPRR register helpers. It is used by the flower parser when it sees `FLOW_DISSECTOR_KEY_PORTS_RANGE`.

## Integration Points
- `spectrum_flower.c` stores allocated source/destination register indices in `rulei` and programs the ACL key element bit corresponding to each register.
- Devlink resource occupancy is registered under `MLXSW_SP_RESOURCE_PORT_RANGE_REGISTERS`.
- Hardware limit is constrained further by ACL key width: each range register maps to one bit in a two-byte key element.

## Risks
- The manager does not use an explicit lock around xarray scans and refcount updates in this file. Correctness depends on the call context or xarray/refcount usage being sufficient for expected serialization.
- On `xa_alloc()` returning `-EBUSY`, extack reports exhausted registers; other allocation errors pass through without a specialized message.
- Destroying a register removes software state but does not explicitly clear the hardware PPRR entry, relying on no ACL rule referencing it after refcount reaches zero.
- `WARN_ON(max > BITS_PER_BYTE * sizeof(u16))` catches excessive hardware capacity but does not fail initialization.

## Test/Build Signals
- Tests should cover deduplication, refcounted release, exhaustion, source and destination range programming, invalid hardware-resource paths, and ACL cleanup after flower parse failures.

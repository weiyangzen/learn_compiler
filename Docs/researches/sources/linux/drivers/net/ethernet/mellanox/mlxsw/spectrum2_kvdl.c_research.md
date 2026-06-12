# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum2_kvdl.c

## Purpose

`spectrum2_kvdl.c` implements the Spectrum-2 KVD linear allocator used by Spectrum-2 and later ASICs. Unlike Spectrum-1's fixed-size linear partitions, it maintains a per-entry-type bitmap sized from firmware resources and asks firmware to delete freed linear records before making the space reusable.

## Important APIs/Data Structures

- `struct mlxsw_sp2_kvdl_part_info` maps each `enum mlxsw_sp_kvdl_entry_type` to a firmware resource type and two resource IDs: one for usage-bit count and one for index range.
- `mlxsw_sp2_kvdl_parts_info[]` defines partitions for adjacency, action sets, PBS, multicast RIGR, IPv6 address, and TNUMT entries.
- `struct mlxsw_sp2_kvdl_part` stores the partition info, firmware-derived usage-bit count, indexes represented by each usage bit, last allocation cursor, and a flexible usage bitmap.
- `struct mlxsw_sp2_kvdl` stores one partition per KVDL entry type.
- `mlxsw_sp2_kvdl_ops` exports init/fini/alloc/free/allocation-size-query callbacks.

## Control Flow

Initialization iterates all partition definitions. Each partition validates the required firmware resources, reads usage-bit count and index range, computes `indexes_per_usage_bit`, allocates the usage bitmap, and initializes `last_allocated_bit` so the first search starts at zero. Allocation converts entry count to KVDL size, computes the needed number of bitmap bits, searches for a contiguous zero-bit range with wraparound, sets the bits, and returns the KVDL index as `bit * indexes_per_usage_bit`. Free first writes an `IEDR` record delete for the relevant resource type, size, and KVDL index; only if firmware deletion succeeds does it clear the bitmap bits. Allocation-size query returns the requested entry count because this backend does not round to fixed Spectrum-1 partition sizes.

## Dependencies

The file depends on kernel bitmap helpers plus `spectrum.h`, `core.h`, `reg.h`, and `resources.h`. It uses `mlxsw_core_res_valid()` / `mlxsw_core_res_get()` for firmware resources, KVDL entry sizing from `spectrum.h`, and `mlxsw_reg_write()` with the `IEDR` register to delete records.

## Integration Points

`spectrum.c` selects `mlxsw_sp2_kvdl_ops` for Spectrum-2, Spectrum-3, and Spectrum-4. ACL, router, NVE, IPv6 address caching, action-set management, PBS, multicast, and tunnel users allocate KVDL entries through the generic KVDL layer, which dispatches to this per-type allocator.

## Risks

- The code assumes `index_range / usage_bit_count` is valid and nonzero. Bad firmware resource data can produce unusable partition geometry.
- `last_allocated_bit` is used as a starting cursor but is not updated after allocation in this file, so allocation always starts from the same effective point after init. That affects distribution and fragmentation behavior.
- Free does not clear local bitmap bits if the firmware `IEDR` delete fails, preventing reuse and potentially leaking allocator capacity.
- There is no explicit locking here; serialization must be provided by the generic KVDL layer or callers.
- The parts array is indexed directly by `enum mlxsw_sp_kvdl_entry_type`; enum changes require updating `mlxsw_sp2_kvdl_parts_info[]`.

## Test/Build Signals

Build signals include resource ID compatibility with `resources.h`, IEDR register packer availability, and ops-table signature compatibility. Runtime signals include successful partition init with valid firmware resources, KVDL allocation/free for each entry type, IEDR deletion success on free, no unexpected `-EIO` or `-ENOBUFS`, and clean teardown without leaked KVDL users.

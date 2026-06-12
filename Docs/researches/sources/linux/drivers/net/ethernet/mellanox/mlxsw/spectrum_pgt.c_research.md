# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_pgt.c

## Purpose
This file manages Spectrum Port Group Table (PGT) multicast IDs and local-port membership programming. It allocates single or contiguous MID ranges, maintains optional software membership entries, and writes SMID2 register updates when ports are added to or removed from a group.

## Important APIs/Data Structures
- Public APIs: `mlxsw_sp_pgt_mid_alloc()`, `mlxsw_sp_pgt_mid_free()`, `mlxsw_sp_pgt_mid_alloc_range()`, `mlxsw_sp_pgt_mid_free_range()`, `mlxsw_sp_pgt_entry_port_set()`, `mlxsw_sp_pgt_init()`, and `mlxsw_sp_pgt_fini()`.
- `struct mlxsw_sp_pgt` owns an IDR of allocated MIDs, exclusive end index from hardware resource `PGT_SIZE`, a mutex, and whether SMPE index is valid.
- `struct mlxsw_sp_pgt_entry` stores a MID index, SMPE index, and list of member ports.
- `struct mlxsw_sp_pgt_entry_port` stores one local port membership.

## Control Flow
Initialization checks the PGT size resource, allocates the manager, initializes the IDR and mutex, records hardware capabilities, and stores it in `mlxsw_sp->pgt`. MID allocation reserves IDR slots, while range allocation uses the current cyclic cursor and rolls back any partial range on failure.

Port membership addition locks the manager, gets or creates a software PGT entry for the MID, writes SMID2 to add the local port, stores the member in the entry list, and unlocks. Deletion looks up the MID and port entry, removes it from the list, writes SMID2 to clear membership, frees the port object, and destroys the PGT entry if no ports remain.

## Dependencies
The file depends on Linux IDR, refcount/list/mutex helpers, `spectrum.h`, and SMID2 register packing in `reg.h`. Hardware capacity comes from `MLXSW_CORE_RES_GET(PGT_SIZE)`.

## Integration Points
- Multicast, flooding, and other group-based forwarding users allocate MIDs and set local port membership through this manager.
- SMPE index validity comes from the parent `mlxsw_sp` capability and is packed into SMID2 writes.
- Finalization warns if the IDR is not empty, making consumers responsible for freeing all MIDs before driver teardown.

## Risks
- `mlxsw_sp_pgt_entry_port_add()` does not check for an already existing port in the software list before creating a new entry; callers should avoid duplicate adds.
- Range allocation uses IDR cursor behavior; consumers expecting a specific base must not assume one.
- Hardware write failure during deletion is ignored by `mlxsw_sp_pgt_entry_port_destroy()`, so software may drop state even if clearing hardware membership failed.
- MID allocation and membership state share the same IDR slots, initially storing NULL and later replacing with entry pointers.

## Test/Build Signals
- Tests should cover single/range allocation and rollback, membership add/delete, duplicate or missing delete behavior, SMPE-valid and invalid modes, and teardown leak warnings.

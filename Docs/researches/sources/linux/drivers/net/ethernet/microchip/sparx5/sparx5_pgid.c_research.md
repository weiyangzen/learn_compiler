# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_pgid.c

## Purpose
Manages Sparx5 PGID allocation state for multicast and reserved forwarding masks. PGIDs are hardware port-group indexes used for CPU, flood, broadcast, and multicast forwarding.

## Important APIs/Data Structures
The file exposes `sparx5_pgid_init()`, `sparx5_pgid_alloc_mcast()`, `sparx5_pgid_free()`, and `sparx5_get_pgid()`. State lives in `sparx5->pgid_map`, with values such as `SPX5_PGID_FREE`, `SPX5_PGID_RESERVED`, and `SPX5_PGID_MULTICAST`.

## Control Flow
Initialization marks all PGIDs free, then reserves all PGIDs up to the CPU PGID. Multicast allocation starts at `PGID_MCAST_START` and returns the first free entry. Free validates that the index is neither reserved nor out of range and is currently allocated before marking it free. `sparx5_get_pgid()` offsets logical PGID constants by the device front-port count.

## Dependencies
Depends on `sparx5_main.h`, device constants `n_pgids` and `n_ports`, and PGID identifiers defined elsewhere in Sparx5 headers.

## Integration Points
Switchdev MDB handling allocates and frees multicast PGIDs. Netdev and packet IFH setup use `sparx5_get_pgid()` for CPU forwarding. Bridge flood-mask and VLAN code update the hardware masks for these indexes in other files.

## Risks
The allocator is first-fit and does not synchronize internally; callers must provide context-level serialization where needed. Incorrect logical-to-hardware PGID offsets can collide with front-port PGIDs. Freeing reserved PGIDs is explicitly rejected.

## Test/Build Signals
Build coverage is straightforward because the file is small. Runtime signals are MDB add/delete success, `-EBUSY` when multicast PGIDs are exhausted, and `-EINVAL` on double-free or reserved/free index misuse.

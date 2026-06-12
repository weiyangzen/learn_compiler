# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_domain.c

## Purpose
`dr_domain.c` implements SWS domain creation, capability discovery, resource initialization, vport capability caching, checksum-recalculation helper table caching, peer-domain mapping, and teardown.

## Important APIs and Data Structures
- Public APIs include `mlx5dr_domain_create()`, `mlx5dr_domain_destroy()`, `mlx5dr_domain_get_vport_cap()`, `mlx5dr_domain_get_recalc_cs_ft_addr()`, `mlx5dr_domain_set_peer()`, and `mlx5dr_domain_is_support_ptrn_arg()`.
- Domain resources include PD, UAR, STE/action ICM pools, send ring, pattern manager, argument manager, kmem caches, definer xarray, peer-domain xarray, vport caps xarray, and checksum flow-table xarray.
- Capability initialization fills `struct mlx5dr_cmd_caps` and per-domain RX/TX defaults/drop ICM addresses.

## Control Flow
Domain creation allocates and initializes base state, queries device/FDB/vport capabilities, validates SW steering support for the requested domain type, sets max ICM sizes, allocates PD/UAR/memory/send resources, creates optional modify-header pattern/argument managers, initializes checksum-recalculation cache and debug dump support, and returns the domain. Vport-cap lookup handles eswitch manager and uplink directly, otherwise dynamically queries and inserts other vports. Destroy checks refcount, synchronizes steering, removes debug dump support, destroys cached checksum tables, releases resources and caps, destroys xarrays/mutexes, and frees the domain.

## Dependencies
- Includes `linux/mlx5/eswitch.h`, `linux/err.h`, and `dr_types.h`.
- Uses command helpers for device, eswitch, vport, GVMI, and sync queries.
- Uses memory pool, send ring, pattern manager, argument manager, firmware helper table, and debug dump APIs.
- Depends on mlx5 core PD/UAR allocation and capability macros.

## Integration Points
- All SWS tables, matchers, rules, actions, ICM pools, and send rings hang off a domain.
- Vport actions call `mlx5dr_domain_get_vport_cap()`.
- TTL checksum workaround in `dr_action.c` calls `mlx5dr_domain_get_recalc_cs_ft_addr()`.
- Peer domains allow destination vport actions to target another VHCA ID.

## Risks
- FDB capability query is required even before NIC domain switch handling; unsupported eswitch-manager capability can fail creation.
- Refcount must reach one before destroy; leaked actions/tables/rules prevent teardown.
- Dynamic vport insertion handles `-EBUSY`, but other failures return `NULL` and must be handled by action creation.
- `mlx5dr_domain_set_peer()` overwrites peer mappings and adjusts refcounts; incorrect use can keep stale domains alive or drop needed references.

## Test and Build Signals
- Domain creation tests should cover NIC RX, NIC TX, FDB, unsupported link type, unsupported steering format, and pattern/argument capability variants.
- Resource-failure injection should verify reverse-order cleanup for PD/UAR/pools/send ring/managers.
- Vport cache tests should cover manager, uplink, dynamic VF/SF, concurrent insert, and peer-domain lookup.
- Destroy tests should verify `-EBUSY` on elevated refcount and successful sync/cleanup at refcount one.

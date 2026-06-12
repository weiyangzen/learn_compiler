# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr.c

## Purpose
This file is the protocol-independent multicast router offload core. It tracks multicast routing tables, VIFs, multicast forwarding cache routes, route-to-VIF relationships, route actions, route stats, and hardware programming through a pluggable `mlxsw_sp_mr_ops` backend.

## Important APIs/Data Structures
- Public APIs: `mlxsw_sp_mr_init()`, `mlxsw_sp_mr_fini()`, route add/delete, VIF add/delete, RIF add/delete/MTU update, table create/destroy/flush/empty.
- `struct mlxsw_sp_mr` stores backend ops/private storage, the table list, delayed stats work, and a table-list mutex.
- `struct mlxsw_sp_mr_table` stores protocol, VR id, VIF array, route list, route hash table, catchall route private storage, and protocol-specific ops.
- `struct mlxsw_sp_mr_route` holds route key, action, min MTU, MFC reference, backend route private pointer, eVIF list, and iVIF link.
- VIF and table ops abstract IPv4 vs IPv6 validation, key creation, star-G detection, and regular VIF classification.

## Control Flow
`mlxsw_sp_mr_table_create()` allocates a table, initializes the route hash/list and VIF lists, creates a catchall trap route in hardware, and links the table into the global MR list. Route addition validates the MFC, creates a route object, links all eVIF/iVIF references from MFC VIF indexes, computes route action, detects duplicates or replace targets, writes hardware through `mr_ops`, inserts into list/hash, and updates the kernel MFC offload flag.

Route action computation traps unresolved/invalid ingress VIFs, star-G routes whose ingress VIF is not an egress VIF, routes with no valid eVIFs, and trap-and-forward routes when an eVIF exists but has no RIF. Otherwise the route forwards in hardware.

VIF and RIF add/delete update route hardware incrementally. Resolving an iVIF can update iRIF and action; resolving an eVIF can add eRIF, update action, and lower min MTU. Unresolving reverses those updates and clears offload flags when needed. Delayed stats work periodically walks all tables/routes and syncs packet/byte counters into kernel MFC structures.

## Dependencies
The file depends on Linux IPv4/IPv6 multicast routing structures (`mr_mfc`, `mfc_cache`, `mfc6_cache`), rhashtable, mutexes, IPv6 helpers, and Spectrum router RIF helpers. Hardware details are delegated through `struct mlxsw_sp_mr_ops`, with the TCAM backend provided by another listed file.

## Integration Points
- Router/VR code creates MR tables per VR/protocol and notifies VIF/RIF changes.
- The TCAM backend consumes `mlxsw_sp_mr_route_params` and updates hardware when the core calls route ops.
- Kernel multicast routing observes `MFC_OFFLOAD` flags and counter fields updated here.
- RIF MTU changes propagate to multicast route min-MTU programming.

## Risks
- Route replacement temporarily shares `route_priv` with the original route; ordering around write, hash insert, and original destroy must remain exact.
- VIF resolution rollback has several partially updated route states and must maintain action, eRIF, iRIF, and MTU consistency.
- Proxy routes are deliberately rejected; duplicate keys are not silently merged.
- Stats work walks shared lists under locks, so route/table destruction must cancel work before freeing global state.
- `MAXVIFS` array indexing is guarded by warnings, but callers still need to avoid invalid VIF indexes.

## Test/Build Signals
- Build should catch protocol structure and ops signature drift.
- Tests should cover IPv4 and IPv6 `(*,G)` and `(S,G)` routes, proxy rejection, route replace, VIF/RIF resolve/unresolve, RIF MTU changes, catchall trap route creation, and periodic counter updates.

# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_repr.h

## Purpose

This header defines the ice port representor interface shared between representor implementation code and the rest of the ice eswitch stack. It declares the representor object layout, statistics structure, representor type enum, and lifecycle/statistics helper APIs.

## Important APIs/Data Structures

- `struct ice_repr_pcpu_stats` contains per-CPU slow-path counters for Rx packets/bytes, Tx packets/bytes, and Tx drops with a `u64_stats_sync` sequence counter.
- `enum ice_repr_type` distinguishes VF representors from SF representors.
- `struct ice_repr` stores the represented source VSI, representor netdev, metadata destination, bridge port linkage, per-CPU stats, ID, parent MAC, type, and either a VF or dynamic SF pointer.
- The embedded `ops` structure gives each representor type `add`, `rem`, and `ready` callbacks, allowing shared code to dispatch lifecycle behavior without type-specific conditionals everywhere.
- Public declarations cover VF/SF creation, destruction, queue start/stop, netdev-to-representor conversion, representor netdev detection, Rx/Tx statistic increments, and lookup by PF/id.

## Control Flow

- Users create typed representors through `ice_repr_create_vf` or `ice_repr_create_sf`, which return initialized `struct ice_repr` objects with appropriate callback operations.
- Callers use `repr->ops.add` and `repr->ops.rem` to register or unregister the representor through the type-specific lifecycle hooks implemented in `ice_repr.c`.
- Packet paths update slow-path counters with `ice_repr_inc_tx_stats` and `ice_repr_inc_rx_stats`.
- Queue state is controlled through `ice_repr_start_tx_queues` and `ice_repr_stop_tx_queues`, which operate on the representor netdev.
- Code that receives a `struct net_device` can validate it with `ice_is_port_repr_netdev` and recover the backing object with `ice_netdev_to_repr`.

## Dependencies

- The header includes `<net/dst_metadata.h>` for `struct metadata_dst`.
- It depends on ice driver types declared elsewhere, including `struct ice_vsi`, `struct ice_vf`, `struct ice_dynamic_port`, `struct ice_esw_br_port`, and `struct ice_pf`.
- It depends on Linux networking types such as `struct net_device`, Ethernet address length `ETH_ALEN`, per-CPU annotations, and `u64_stats_sync`.
- Implementation users also need xarray-backed PF eswitch storage and devlink/eswitch definitions, but those are intentionally not included here.

## Integration Points

- `ice_repr.c` implements all functions declared here and owns allocation, registration, stats aggregation, and devlink interactions.
- Eswitch transmit and receive paths use this contract to map between netdevs, source VSIs, metadata destinations, and representor statistics.
- VF and SF management code can store the returned representor and call its type-specific operations through the `ops` callbacks.
- Bridge offload code can attach state through `br_port`, and packet metadata paths can use `dst`.

## Risks

- The union holding `vf` or `sf` is only safe when interpreted according to `type`. Any caller that ignores `type` can dereference the wrong object.
- The header exposes the full `struct ice_repr` layout, so unrelated code can mutate lifecycle fields directly unless conventions are maintained.
- Per-CPU stats require matching allocation and free in implementation code; using the statistic increment helpers before stats allocation or after destruction would be unsafe.
- The `ops.ready` callback returns an int even though it behaves like a readiness predicate in some callers. New implementations need to preserve the existing polarity expected by `ice_repr.c`.

## Test/Build Signals

- Build signal: all users should compile with one consistent definition of `struct ice_repr`, especially users that access union members or callbacks.
- Lifecycle signal: VF and SF creation should fill `type`, the correct union member, `parent_mac`, and all three operation callbacks.
- Lookup signal: `ice_repr_get` users should be able to retrieve a representor by the same ID stored in `repr->id`.
- Stats signal: packet paths should update only through the declared helpers so per-CPU synchronization remains consistent.

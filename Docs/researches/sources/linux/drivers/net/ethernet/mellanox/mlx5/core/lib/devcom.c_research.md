# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/devcom.c

## Purpose
Implements mlx5 device communication groups. It registers core devices, groups matching components across devices, provides peer iteration, sends component events with rollback, and supplies component-level synchronization.

## Important APIs/Data Structures
Public APIs include device register/unregister, component register/unregister, event send, component size, ready state, peer iteration begin/end, peer data retrieval in locked or RCU contexts, and component lock helpers. Internal structures are `mlx5_devcom_dev`, `mlx5_devcom_comp`, `mlx5_devcom_comp_dev`, and `mlx5_devcom_key`. Global device and component lists are protected by separate mutexes; each component owns an rwsem and kref.

## Control Flow
Device registration checks for duplicates and adds a kref-backed device object. Component registration finds an existing component with matching ID/key/net and identical handler or creates a new component, then adds this device's data pointer to its peer list. `mlx5_devcom_send_event()` takes the component write lock, calls peers in order, and on failure walks previous peers in reverse with the rollback event. Peer iteration takes a read lock and requires the component ready flag.

## Dependencies
Uses Linux list, kref, mutex, rwsem, RCU pointer primitives, lockdep classes, possible net namespaces, and mlx5 logging. The header supplies match attributes and component IDs.

## Integration Points
Used by mlx5 subsystems that coordinate multiple devices: eswitch offloads, multiport virtualization, HCA ports, scalable device groups, and shared clocks. `clock.c`, `mpesw.c`, and `ipsec_fs_roce.c` use devcom for shared ownership and peer lookup.

## Risks
Handlers must match for all devices in the same component; mismatches reject registration. Component readiness is global to the component, not per device. `mlx5_devcom_get_next_peer_data_rcu()` depends on callers holding an RCU read section. Event rollback is best-effort and ignores rollback handler errors. Lock ordering across devcom and subsystem mutexes must remain consistent.

## Test/Build Signals
Test duplicate device registration, component key matching including namespace flag, event success/failure rollback order, peer iteration with ready false/true, unregister while peers exist, and lockdep coverage for component rwsem classes.

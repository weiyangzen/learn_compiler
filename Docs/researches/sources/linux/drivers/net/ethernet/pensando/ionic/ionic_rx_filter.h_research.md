# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_rx_filter.h

## Purpose
- Declares the Ionic RX filter software cache used to track firmware receive filters by hash key and firmware id.
- Exposes the filter lifecycle, lookup, replay, sync, MAC-list, and VLAN-list APIs used by the LIF and netdev paths.

## Important APIs/Data Structures
- `IONIC_RXQ_INDEX_ANY` marks filters that are not bound to a specific RX queue.
- `enum ionic_filter_state` defines synchronized, newly pending, and old pending-delete filter states.
- `struct ionic_rx_filter` stores `flow_id`, firmware `filter_id`, `rxq_index`, state, original `ionic_rx_filter_add_cmd`, and two hlist nodes.
- `struct ionic_rx_filters` owns the spinlock and two 1024-entry hlist arrays, `by_hash` and `by_id`.
- Public prototypes include filter init/deinit, replay, save, lookup by VLAN or address, packet-class steering lookup, sync, address list operation, and VLAN add/delete.

## Control Flow
- Callers initialize `struct ionic_rx_filters` before filter use, then use add/delete/list APIs to move entries among NEW, SYNCED, and OLD states.
- Lookup APIs traverse `by_hash`, while replay/delete paths can traverse or rebuild `by_id`.
- Sync and replay operations use the declarations here to coordinate software state with firmware filter ids.

## Dependencies
- Requires Ionic firmware command types such as `struct ionic_rx_filter_add_cmd` and LIF/admin context declarations from included driver headers.
- Uses kernel hlist and spinlock types through transitive includes from the implementation and Ionic headers.
- Hash sizing depends on `BIT()` and `IONIC_RX_FILTER_HASH_BITS`.

## Integration Points
- Included by `ionic_rx_filter.c` and other Ionic components that need to add, delete, replay, or query RX filters.
- The `ionic_rx_filters` member is embedded in `struct ionic_lif`, tying this API to each logical interface.
- MAC/VLAN list operations connect netdev configuration changes to firmware filter commands.

## Risks
- The hash arrays are large enough for ordinary use but collisions are expected; all lookup paths must continue checking full match fields.
- State values are shared between asynchronous change-list handling and adminq sync, so new callers must preserve lock discipline.
- Header exposes mutable filter pointers; callers must avoid using returned filters outside the lock lifetime unless the surrounding path guarantees stability.

## Test/Build Signals
- Build signal is successful inclusion with both RX filter implementation and LIF code.
- Runtime signal is correct filter retention across init/deinit, netdev address changes, VLAN changes, and device reset replay.
- Static checks should confirm no caller mutates hlist nodes or state without `lif->rx_filters.lock`.

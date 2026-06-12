# Research: sources/linux/net/tipc/name_distr.h

## Purpose
`name_distr.h` declares the on-wire publication item used by TIPC name distribution and exposes the functions that publish, withdraw, replay, receive, purge, and reinitialize distributed name-table state.

## Important APIs/data structures
- `ITEM_SIZE` aliases `sizeof(struct distr_item)` for payload packing.
- `struct distr_item` contains network-order `type`, `lower`, `upper`, `port`, and `key` fields. It deliberately omits the publishing node because all items in a distributor message share the message origin.
- `tipc_named_publish()` and `tipc_named_withdraw()` return distributor skbs for local publication changes.
- `tipc_named_node_up()` sends bulk state to a specific peer.
- `tipc_named_rcv()` drains a node's name-distributor queue and applies updates.
- `tipc_named_reinit()` refreshes local publication addresses when local network identity changes.
- `tipc_publ_notify()` purges publications associated with a failed node and adjusts replicast accounting.

## Control flow
The header defines a small boundary between name-table mutation and node/link transport. Local name-table code calls publish/withdraw functions after insertion/removal. Node code calls node-up, receive, and purge functions when link/node state changes. The payload item is always encoded in network byte order so the implementation converts at serialization and receive time.

## Dependencies
- Includes `name_table.h` for `struct publication` and related service-range definitions.
- Uses `struct net`, `struct sk_buff`, `struct sk_buff_head`, and `struct list_head` from kernel networking/list infrastructure.
- Constants `PUBLICATION` and `WITHDRAWAL` are defined in `msg.h`, not in this header, so users must include the normal TIPC message context.

## Integration points
- Name-table implementation owns publication creation/removal and calls into this API for cluster distribution.
- Node implementation owns remote-node lifecycle and calls this API for replay, receive, and purge.
- Link/broadcast code carries `NAME_DISTRIBUTOR` packets whose payload is an array of `distr_item`.

## Risks
- Consumers must respect the network-byte-order contract; direct arithmetic on fields without conversion is wrong.
- `ITEM_SIZE` is part of the packing contract. Changing `struct distr_item` changes MTU packing and receive count calculations.
- The absence of a node field means message-origin validation must be handled by the transport/header path.

## Test/build signals
- Header build coverage is provided by `name_distr.c`, `name_table.c`, and `node.c`.
- ABI-style tests should confirm `distr_item` layout and item count handling across mixed-endian systems.
- Integration tests should verify that node-up replay and node-down purge preserve name-table consistency.

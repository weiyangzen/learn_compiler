# Research: sources/linux/include/rdma/lag.h

## Purpose
This header declares RDMA link aggregation helpers for selecting and releasing the RoCE transmit slave netdevice used by an address handle.

## Important APIs/Data Structures
`enum rdma_lag_flags` currently provides `RDMA_LAG_FLAGS_HASH_ALL_SLAVES`. The APIs are `rdma_lag_get_ah_roce_slave` and `rdma_lag_put_ah_roce_slave`.

## Control Flow
RoCE code asks for a transmit slave using an `ib_device` and `rdma_ah_attr`; when it is done with the netdevice reference it calls the put helper. Selection is delegated to net LAG support.

## Dependencies
It depends on Linux `net/lag.h`, `struct net_device`, `struct ib_device`, `struct rdma_ah_attr`, and GFP allocation flags.

## Integration Points
Address handle creation and packet transmission paths can use this helper to bind RoCE traffic to a LAG slave. `struct ib_device` also carries `lag_flags`, linking device configuration to these helpers.

## Risks
The main risks are netdevice reference leaks, stale slaves during LAG reconfiguration, and inconsistent hashing if AH attributes do not capture the intended flow identity. Non-RoCE users should not assume these helpers apply.

## Test/Build Signals
Signals include RoCE provider builds with bonding/team support, AH creation over LAG devices, failover/rebalance tests, reference-count leak checks on netdevice unregister, and traffic distribution validation when hash-all-slaves is enabled.

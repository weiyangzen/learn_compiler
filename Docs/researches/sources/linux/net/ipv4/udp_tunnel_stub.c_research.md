# Research: sources/linux/net/ipv4/udp_tunnel_stub.c

## Purpose
This small file provides the global `udp_tunnel_nic_ops` symbol used as an indirection point between UDP tunnel helpers and the optional UDP tunnel NIC offload implementation.

## Important APIs/data structures
- `const struct udp_tunnel_nic_ops *udp_tunnel_nic_ops` is defined here.
- The symbol is exported with `EXPORT_SYMBOL_GPL`.

## Control flow
There is no runtime control flow in this file. It only defines a pointer initialized to `NULL`. `udp_tunnel_nic.c` later publishes its concrete operations table by assigning this pointer during late initialization and clears it during cleanup.

## Dependencies
The only included header is `<net/udp_tunnel.h>`, which declares `struct udp_tunnel_nic_ops` and the external pointer contract.

## Integration points
The stub lets callers compile against a stable symbol even when the full NIC offload implementation is initialized separately. UDP tunnel helper wrappers can check or call through this pointer while `udp_tunnel_nic.c` owns the real implementation lifecycle.

## Risks
The risk is mostly lifecycle-related: callers must tolerate a `NULL` pointer before late init or after module cleanup, and updates must be protected by the synchronization expected by users of the pointer. The implementation file uses RTNL while publishing and clearing it.

## Test/build signals
Build validation is symbol resolution: users of `udp_tunnel_nic_ops` should link even before the real operation table is installed. Runtime validation is indirect through tunnel NIC offload tests that observe the pointer moving from `NULL` to the implementation ops and back on cleanup.

# Research: sources/linux/include/net/netdev_netlink.h

## Purpose
This header defines private per-socket state for netdev netlink interactions.

## Important APIs and Data Structures
`struct netdev_nl_sock` currently contains a boolean `bound` field indicating whether a netlink socket has completed binding for netdev notifications or commands.

## Control Flow
Netdev netlink code can attach this state to a socket, set `bound` during bind, and reject or tailor operations based on binding state.

## Dependencies
It depends on netlink socket users but has no includes of its own beyond the guard.

## Integration Points
The integration point is the netdev generic netlink/netlink control path.

## Risks
The risk is low, but future fields must preserve initialization behavior so unbound sockets cannot receive operations intended only for bound clients.

## Test and Build Signals
Build signal is netdev netlink code compiling with the state struct. Runtime signal is correct bind-state enforcement.

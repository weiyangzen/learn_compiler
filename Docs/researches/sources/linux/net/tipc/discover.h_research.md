# Research: sources/linux/net/tipc/discover.h

## Purpose
`discover.h` declares the bearer discovery interface used by TIPC bearer and node management code. It intentionally hides `struct tipc_discoverer` internals while exposing lifecycle, destination-count, reset, and receive entry points.

## Important APIs/data structures
- `struct tipc_discoverer` is forward-declared and opaque to callers.
- `tipc_disc_create()` initializes discovery for a bearer and returns an skb clone for initial transmission.
- `tipc_disc_delete()` tears down discovery state.
- `tipc_disc_reset()` rebuilds discovery state for an existing bearer.
- `tipc_disc_add_dest()` and `tipc_disc_remove_dest()` update the number of discovered nodes.
- `tipc_disc_rcv()` processes an incoming discovery skb for a bearer.

## Control flow
Callers create discovery after enabling a bearer, send the initial skb if returned, then let the timer in `discover.c` continue periodic discovery. When nodes are linked or removed, callers update the destination count. Incoming discovery packets are forwarded to `tipc_disc_rcv()`. Bearer shutdown calls `tipc_disc_delete()`.

## Dependencies
The header refers to `struct net`, `struct tipc_bearer`, `struct tipc_media_addr`, and `struct sk_buff`, which are supplied by including TIPC core and bearer headers in users. It does not include those headers itself.

## Integration points
- Used by bearer setup/shutdown code to manage `b->disc`.
- Used by receive paths to hand discovery messages to `discover.c`.
- Destination count APIs are driven by node/link state transitions.

## Risks
- Because the header uses forward declarations without includes, source files must include the right core/bearer definitions before or alongside it.
- `tipc_disc_create()` ownership is split between discoverer state and returned skb clone; callers must handle the returned skb without assuming ownership of the template.
- Destination count APIs assume balanced calls from link lifecycle.

## Test/build signals
- Compile users with strict warnings to catch missing type declarations.
- Bearer lifecycle tests should verify create/reset/delete ordering and balanced add/remove destination calls.

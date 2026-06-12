# Research: sources/linux/net/xfrm/xfrm_nat_keepalive.c

## Purpose
`xfrm_nat_keepalive.c` sends periodic one-byte UDP NAT keepalive packets for ESP states with UDP encapsulation and a configured keepalive interval. It is per-network-namespace scheduled work backed by per-CPU raw UDP control sockets.

## Important APIs/data structures
- `struct nat_keepalive` snapshots the netns, family, addresses, UDP ports, and mark from an XFRM state.
- Per-CPU `sock_bh_locked` sockets are maintained for IPv4 and, when enabled, IPv6.
- `xfrm_nat_keepalive_state_updated()` schedules work when a state gains an interval.
- `xfrm_nat_keepalive_net_init()` and `xfrm_nat_keepalive_net_fini()` manage per-net delayed work.
- `xfrm_nat_keepalive_init()` and `xfrm_nat_keepalive_fini()` create and destroy per-CPU control sockets.

## Control flow
The delayed work walks ESP states in the netns. For each state with an interval, it compares `lastused`, `nat_keepalive_expiration`, and current time under the state lock. If due, it snapshots state fields, releases the lock, builds a UDP packet containing `0xff`, and sends it through IPv4 or IPv6 routing using the per-CPU control socket. The earliest next expiration reschedules the delayed work.

## Dependencies
The file depends on XFRM state walking, ESP state fields, UDP encapsulation ports, IPv4/IPv6 routing and transmit helpers, per-CPU control sockets, delayed work, and marks from `xfrm_smark_get()`.

## Integration points
XFRM state update paths call `xfrm_nat_keepalive_state_updated()`. Per-net XFRM initialization calls the net init/fini functions, and address-family XFRM setup calls the exported init/fini helpers for control sockets.

## Risks
Keepalive generation assumes `x->encap` is valid when an interval is configured. Work scheduling uses real seconds; state updates and packet sends must avoid holding the state lock during routing. Per-CPU socket netns switching must restore `init_net` after send attempts. IPv6 checksum handling must produce a valid nonzero UDP checksum.

## Test/build signals
Runtime signals include control socket creation per CPU, delayed work scheduling after state update, IPv4 and IPv6 one-byte UDP keepalives with correct ports/addresses/marks, no keepalives before interval expiry since `lastused`, and work cancellation during netns teardown.

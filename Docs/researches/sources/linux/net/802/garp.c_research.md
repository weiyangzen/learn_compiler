# Research: sources/linux/net/802/garp.c

## Purpose
This file implements the IEEE 802.1D Generic Attribute Registration Protocol applicant logic used by protocols such as GVRP.

## Important APIs/data structures
- `garp_applicant_state_table` encodes state transitions and transmit actions.
- `struct garp_applicant` owns the attribute red-black tree, transmit queue, join timer, and lock.
- `garp_request_join()` and `garp_request_leave()` are exported attribute operations.
- `garp_init_applicant()` and `garp_uninit_applicant()` attach applicant state to a netdevice.
- `garp_register_application()` registers the application with the STP SAP demux.

## Control flow
Applications register a `struct garp_application`, which installs `garp_pdu_rcv()` as the STP protocol receiver. Per-device applicant initialization allocates port/applicant state, subscribes to the multicast group, and starts the randomized join timer. Join requests create or reuse attributes and feed the applicant state machine. Timer ticks emit pending JOIN/LEAVE attributes into PDUs, queue LLC headers, transmit queued skbs, and rearm. Receive parsing validates the GARP protocol ID, iterates messages and attributes, and feeds remote events into local attribute state.

## Dependencies
The file depends on timers, skbs, netdevice multicast filters, rtnl/RCU pointers on `dev->garp_port`, red-black trees, LLC/STP APIs, unaligned accessors, and `net/garp.h`.

## Integration points
`vlan_gvrp.c` uses this API to advertise VLAN IDs. `stp.c` delivers GARP PDUs by group address. Netdevices hold the per-port pointer used by applications.

## Risks
The state machine is table-driven and sensitive to event correctness. PDU parsing has a notable `dlen = sizeof(*ga) - ga->len` expression, so length handling deserves scrutiny in tests and audits. Allocation is often `GFP_ATOMIC`; failed PDU or attribute allocation can delay advertisement. Timer shutdown and final transmit on uninit must avoid use-after-free with RCU readers.

## Test/build signals
Build requires `CONFIG_GARP` and STP/LLC. Runtime validation should include GVRP joins/leaves, multicast group subscription, timer-driven retransmit, malformed PDU drops, application unregister, and lockdep/RCU clean shutdown.

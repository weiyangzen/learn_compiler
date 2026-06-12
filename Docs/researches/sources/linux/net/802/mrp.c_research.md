# Research: sources/linux/net/802/mrp.c

## Purpose
This file implements the IEEE 802.1Q Multiple Registration Protocol applicant used by MVRP and similar MRP applications.

## Important APIs/data structures
- `mrp_applicant_state_table` maps applicant state and event to the next state.
- `mrp_tx_action_table` maps states to vector transmit actions.
- `struct mrp_applicant` stores attributes in an RB tree, timers, queue, active flag, and lock.
- Exported APIs include `mrp_request_join()`, `mrp_request_leave()`, `mrp_init_applicant()`, `mrp_uninit_applicant()`, `mrp_register_application()`, and `mrp_unregister_application()`.

## Control flow
Application registration installs a packet handler with `dev_add_pack()`. Device applicant initialization allocates port/applicant state, joins the multicast group, and starts both randomized join and periodic timers. Join and leave calls create or find attributes and feed state-machine events. The join timer emits pending vector attributes and transmits queued PDUs; the periodic timer triggers periodic declaration while active. Receive parsing drops other-host frames, validates the version, parses message and vector-attribute structures, expands packed three-events-per-byte vectors, increments consecutive attribute values, and applies remote events.

## Dependencies
MRP depends on netdevice packet handlers, multicast filter APIs, timers, RCU/rtnl pointers on `dev->mrp_port`, RB trees, skb header access helpers, unaligned accessors, and `net/mrp.h`.

## Integration points
`vlan_mvrp.c` registers an MVRP application and uses join/leave calls for VLAN IDs. Netdevices provide per-port storage and packet delivery via the registered EtherType.

## Risks
The vector encoding is compact and error-prone; offset accounting, value incrementing, and skb control-buffer size checks are critical. Timers run concurrently with unregister, so the `active` flag and `timer_shutdown_sync()` ordering matter. Allocation failures can suppress or delay advertisements.

## Test/build signals
Build requires `CONFIG_MRP`. Runtime tests should include MVRP VLAN join/leave, periodic redeclaration, malformed vector attributes, oversized attribute lengths rejected by skb control-buffer checks, multicast group cleanup, and packet handler unregister.

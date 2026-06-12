# Research: sources/linux/include/net/failover.h

## Purpose
`failover.h` defines the generic network failover interface for coordinating a failover netdevice with slave devices.

## Important APIs/data structures
Important types are `struct failover_ops`, containing slave register/unregister/link/name/frame callbacks, and `struct failover`, containing list node, RCU failover device pointer, netdevice tracker, and RCU ops pointer. Public APIs are `failover_register`, `failover_unregister`, and `failover_slave_unregister`.

## Control flow
A failover master registers with callbacks. As slave netdevices appear, change, receive frames, or unregister, the core invokes the relevant callbacks to bind/unbind and handle frames/link/name updates. Unregister tears down the failover relationship.

## Dependencies
It depends on netdevice, RCU pointers, netdevice trackers, sk_buffs, and RX handler result types.

## Integration points
It integrates virtual failover drivers with physical or paravirtual slave netdevices and netdevice notifier/RX handler paths.

## Risks
RCU-protected device and ops pointers require correct lifetime handling. Callback failures during pre-register paths must leave state consistent. Frame handling must avoid loops and preserve skb ownership rules.

## Test/build signals
Build coverage comes from failover users. Runtime tests should cover slave hotplug, failover registration/unregistration, link/name changes, RX frame redirection, and slave unregister races.

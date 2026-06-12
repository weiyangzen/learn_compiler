# Research: sources/linux/include/linux/can/dev.h

## Purpose
Defines the common CAN network device driver interface, including private state, device allocation, registration, restart, bus-off, timing, termination, timestamping, and transmit validation helpers.

## Important APIs/Data Structures
`enum can_mode` and `enum can_termination_gpio` describe controller mode and GPIO termination state. `struct can_priv` stores device pointer, stats, arbitration/data timing, clock, termination, echo SKBs, state, ctrlmode, restart work, and driver callbacks. APIs cover allocation, setup, open/close, register/unregister, netlink registration, timestamping, restart, bus-off, and state changes.

## Control Flow
Drivers allocate a CAN netdevice, initialize `can_priv`, register it, open/close via common helpers, validate outgoing SKBs, and report bus state changes. Inline checks gate CAN FD/XL and silent modes before transmit.

## Dependencies
Includes CAN core headers, error, length, netlink, skb, ethtool, and netdevice headers.

## Integration Points
Used by nearly all CAN controller drivers and by CAN netlink/rtnl operations.

## Risks
`can_dev_dropped_skb()` frees invalid SKBs and increments drops; callers must not reuse them. Ctrlmode support masks must accurately represent hardware or userspace can configure impossible modes.

## Test/Build Signals
Tests should cover allocation/free, netdevice registration, netlink ctrlmode changes, FD/XL MTU handling, bus-off/restart, timestamp ops, and transmit drop decisions.

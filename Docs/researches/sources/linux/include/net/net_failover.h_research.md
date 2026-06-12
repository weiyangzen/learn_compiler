# Research: sources/linux/include/net/net_failover.h

## Purpose
This header defines the net failover helper interface for pairing a primary netdev with a standby device.

## Important APIs and Data Structures
`struct net_failover_info` stores primary and standby netdevices, trackers for each, and a primary slave RX handler result. APIs create and destroy a failover object for a standby device. Feature masks define VLAN and encapsulation features propagated across failover devices.

## Control Flow
A standby driver creates a failover instance, later primary/standby devices are associated by failover core logic, and destroy releases the pairing and tracked device references.

## Dependencies
It depends on `linux/netdevice.h`, `net/failover.h`, netdevice trackers, and feature-bit definitions.

## Integration Points
It integrates virtual failover netdevices with primary/standby lower devices, commonly for paravirtual or migration-aware networking.

## Risks
Device lifetime and tracker correctness are important. Feature propagation must remain conservative so the failover netdev does not advertise capabilities unavailable on one leg.

## Test and Build Signals
Build signals are failover-enabled network driver builds. Runtime signals include failover object creation, primary/standby attachment, RX handler behavior, feature negotiation, and clean destroy.

# Research: sources/linux/include/net/net_shaper.h

## Purpose
This header defines a generic net shaper abstraction for configuring hierarchical or queue-bound traffic shaping through device or devlink operations.

## Important APIs and Data Structures
It defines `enum net_shaper_binding_type`, `struct net_shaper_binding`, `struct net_shaper_handle`, `struct net_shaper`, and `struct net_shaper_ops`. Handles identify shapers by scope and ID; shapers carry metric, bw_min, bw_max, burst, priority, weight, and parent handle; ops provide get/set/delete/group capabilities.

## Control Flow
A consumer identifies a binding such as a netdev or devlink object, builds a shaper handle, and invokes driver `net_shaper_ops` to query, configure, delete, or group shapers. Parent handles allow hierarchical relationships where supported.

## Dependencies
It depends on netdevice/devlink forward declarations, netlink extended acknowledgements, and UAPI net shaper attributes.

## Integration Points
It integrates drivers with netlink/devlink-facing traffic shaping configuration; MANA also stores a `net_shaper_handle` in its port context.

## Risks
Drivers must validate unsupported metrics and hierarchy/grouping requests and report clear extack errors. Handle scope/ID mismatches can apply shaping to the wrong queue or device.

## Test and Build Signals
Build signals include drivers or core code compiling against `net_shaper_ops`. Runtime signals include successful get/set/delete/group netlink operations and accurate extack failures for unsupported modes.

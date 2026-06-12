# Research: sources/linux/include/net/mctpdevice.h

## Purpose
This header defines the netdevice attachment layer for MCTP, including per-device state, binding operations, and reference helpers.

## Important APIs and Data Structures
`struct mctp_dev` stores the underlying `net_device`, refcount, network ID, route list, address list, flow state, physical binding, and a key pointer. `struct mctp_netdev_ops` provides binding-specific `alloc_skb` and `prepare_tx` callbacks. APIs get devices under RTNL or RCU-style contexts, register/unregister MCTP netdevices, hold/put references, and associate/release socket keys.

## Control Flow
A binding registers a net_device with MCTP operations, which creates an `mctp_dev` and lets route/neighbour code attach local EIDs. TX paths ask the binding to allocate and prepare skbs. Unregister removes device routes and releases keys before dropping the device reference.

## Dependencies
It depends on `net_device`, refcount/list primitives, MCTP route/key types, and binding-specific physical media support.

## Integration Points
This is the bridge from the protocol objects in `mctp.h` to actual Linux netdevices and hardware bindings.

## Risks
Reference ownership and RTNL/RCU lookup context matter. A stale key pointer or unregister race can break route cleanup or message delivery. Binding callbacks must allocate enough headroom and encode link-layer framing correctly.

## Test and Build Signals
Build signals include MCTP binding drivers compiling with `mctp_netdev_ops`. Runtime signals include register/unregister events, local-route cleanup on device removal, and successful TX preparation through binding callbacks.

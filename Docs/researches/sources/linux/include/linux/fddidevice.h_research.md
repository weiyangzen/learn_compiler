# Research: sources/linux/include/linux/fddidevice.h

## Purpose
This header exposes the kernel-side FDDI network-device packet classification hook.

## Important APIs/Data Structures
It includes `linux/if_fddi.h`, forward-declares `struct net_device`, and declares `__be16 fddi_type_trans(struct sk_buff *skb, struct net_device *dev)`.

## Control Flow
FDDI receive paths pass an skb and device to `fddi_type_trans()`, which classifies the frame protocol for the network stack.

## Dependencies
The direct dependency is `linux/if_fddi.h`; the function signature also depends on skb and netdevice types declared elsewhere.

## Integration Points
FDDI drivers integrate with the generic networking receive path through this protocol translation helper.

## Risks
Incorrect protocol translation can route frames to the wrong upper-layer protocol or drop valid traffic.

## Test/Build Signals
Build signals are FDDI drivers compiling. Runtime signals are packet receive tests that validate skb protocol fields after FDDI frame ingestion.

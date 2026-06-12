# Research: sources/linux/drivers/net/arcnet/arc-rawmode.c

## Purpose
This file implements ARCnet raw-mode encapsulation, which sends ARCnet frames without a soft protocol header. It is intended mainly for Linux-to-Linux raw ARCnet use.

## Important APIs/Data Structures
- `rawmode_proto` is a `struct ArcProto` with suffix `'r'`, MTU `XMTU`, and raw receive/header/transmit callbacks.
- `rx()` allocates an skb, copies card data into an ARCnet skb, and submits it with protocol `ETH_P_ARCNET`.
- `build_header()` creates only the ARCnet hardware header.
- `prepare_tx()` lays out packet data into ARCnet 256/512-byte buffer offsets.

## Control Flow
Module init replaces default protocol-map entries with raw mode, updates the broadcast protocol if still default, and sets `arc_proto_default` to raw mode. Receive computes the card buffer offset from packet length, copies data, and calls `netif_rx()`. Transmit removes the hard-header length from the payload length, chooses normal or extended offset encoding, copies header and payload to the card buffer, and records the destination for ACK handling.

## Dependencies
The module depends on ARCnet core globals and helpers from `arcdevice.h`, skb allocation, netdevice APIs, and the hardware callbacks installed by chipset drivers.

## Integration Points
It registers itself by modifying `arc_proto_map`, `arc_bcast_proto`, and `arc_proto_default`, and unregisters through `arcnet_unregister_proto()`. The ARCnet core calls its callbacks when a packet's protocol map entry resolves to raw mode.

## Risks
Raw mode has no protocol byte, so interoperability is limited and protocol autodetection is weaker than RFC encapsulations. Length/offset calculations must match ARCnet hardware constraints around MTU, MinTU, and XMTU. Allocation failures increment `rx_dropped`.

## Test/Build Signals
Build is controlled by `CONFIG_ARCNET_RAW`. Runtime signals include the module load info message and successful `ETH_P_ARCNET` packet delivery through `netif_rx()` during receive tests.

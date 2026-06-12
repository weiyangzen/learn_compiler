# Research: sources/linux/drivers/net/ethernet/sun/sunvnet_common.h

## Purpose
This header defines the shared data model and function contract for Sun LDOM virtual-network common code. It captures MTU/ring/offload limits, per-port TX entries, per-port stats, vnet-port state, multicast entries, vnet aggregate state, and exported helper prototypes.

## Important APIs/Data Structures
Key constants include `VNET_CLEAN_TIMEOUT`, `VNET_MAXPACKET`, `VNET_TX_RING_SIZE`, `VNET_TX_WAKEUP_THRESH`, `VNET_MINTSO`, `VNET_MAXTSO`, `VNET_MAX_MTU`, `VNET_PACKET_SKIP`, `VNET_MAXCOOKIES`, and `VNET_MAX_TXQS`.

Core structures are `struct vnet_tx_entry`, `struct vnet_port_stats`, `struct vnet_port`, `struct vnet_mcast_entry`, and `struct vnet`. `struct vnet_port` embeds `struct vio_driver_state`, peer MAC/hash state, switch/vsw/TSO flags, TX cookie storage, timers, negotiated MTU/TSO length, NAPI state, queued event bits, and TX queue index. `struct vnet` holds the netdevice, lock, queue usage, RCU port list/hash, multicast list, local MAC, and port count.

The header declares common lifecycle, TX/RX, VIO, NAPI, multicast, reset, port status, and queue-accounting functions exported by `sunvnet_common.c`.

## Control Flow
The header establishes conventions used by callers: `to_vnet_port` converts embedded VIO state to port state; `vnet_hashfn` maps destination MACs to one of sixteen port buckets; `VNET_PORT_TO_NET_DEVICE` chooses the netdevice location differently for vnet versus vsw ports. TX callers pass a port-selection callback into `sunvnet_start_xmit_common`, while VIO callbacks call the common attribute, event, poll, and handshake helpers.

## Dependencies
It includes `<linux/interrupt.h>` and relies on netdevice, skbuff, timer, list, hlist, spinlock, VIO, and LDC types supplied by includers. Constants depend on Ethernet and VLAN header sizes plus `PAGE_SIZE` and `HZ`.

## Integration Points
`sunvnet.c` uses this header for all shared state and delegates netdev/VIO operations to the common implementation. Related virtual-switch code can share the same common functions by setting the `vsw` and `switch_port` fields appropriately and using `VNET_PORT_TO_NET_DEVICE`.

## Risks
The structures are shared between protocol, datapath, timer, and NAPI contexts, so field ownership and locking matter. `vnet_port_stats` is intentionally all `u32` and `NUM_VNET_PORT_STATS` depends on that invariant. Hashing uses only the final two MAC bytes, so collisions are expected and list traversal must remain correct. `VNET_MAXCOOKIES` is derived from maximum packet size and page size; changes affect LDC mapping capacity.

## Test/Build Signals
Build validation comes from compiling `sunvnet.c` and `sunvnet_common.c` together. Runtime signals include correct queue index assignment within `VNET_MAX_TXQS`, stats export matching `NUM_VNET_PORT_STATS`, MAC-hash lookup behavior, VIO state conversion through `to_vnet_port`, and correct netdevice selection for vnet versus vsw ports.

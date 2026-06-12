# Research: sources/linux/drivers/misc/sgi-xp/xpnet.c

## Purpose
`xpnet.c` implements the SGI Cross Partition Network adapter, an Ethernet-like `xp0` netdevice layered over XPC messages. It lets UV partitions exchange network packets by sending small embedded packet data or physical addresses for remote copy.

## Important APIs/Data Structures
The core wire format is `struct xpnet_message`, which carries version, magic, optional embedded bytes, physical buffer address, size, and cacheline alignment offsets. `struct xpnet_pending_msg` tracks one skb across multiple asynchronous partition sends using an atomic reference count. The file registers `xpnet_netdev_ops` with open, stop, transmit, timeout, MAC set, and address validation callbacks.

## Control Flow
Module init rejects non-UV systems, allocates the broadcast partition bitmap, creates `xp0`, assigns a locally administered MAC containing `xp_partition_id`, and registers the netdevice. `ndo_open` connects to `XPC_NET_CHANNEL`; connection callbacks add/remove partitions from the broadcast bitmap and handle incoming messages. Transmit builds an `xpnet_message`, embeds small packets when possible, otherwise describes an aligned physical range, and sends to one target partition or all connected partitions with `xpc_send_notify()`. Receive validates version/magic, allocates an skb, copies embedded data or performs `xp_remote_memcpy()`, passes the skb to the network stack, and acknowledges the XPC payload with `xpc_received()`.

## Dependencies
The driver depends on the common XP/XPC APIs in `xp.h`, Linux netdevice/etherdevice APIs, skb allocation and accounting, bitmap helpers, and remote physical memory copy via `xp_remote_memcpy()`. It depends on UV system detection through `is_uv_system()`.

## Integration Points
XPNET opens XPC channel `XPC_NET_CHANNEL` and uses XPC connection activity callbacks for both control and packet delivery. The MAC address encodes destination partition id in octets starting at `XPNET_PARTID_OCTET`; all-`0xff` destination is treated as broadcast to connected partitions. Netdevice statistics reflect XPC transfer success/failure paths.

## Risks
The receive path has a suspicious nested comment terminator in the `xp_remote_memcpy()` error branch, which would be a compile-sensitive area in this source snapshot. The driver assumes cacheline-aligned physical ranges and limits MTU based on BTE constraints. Asynchronous sends share one skb across recipients, so `xpnet_pending_msg.use_count` must stay balanced even on send failure. Multicast is explicitly disabled, and IPv6 multicast-like packets with first byte `0x33` are dropped.

## Test/Build Signals
Build requires SGI XP/XPC support and network support on a UV target. Runtime signals are registration of `xp0`, successful `xpc_connect()` on interface up, carrier transitions as partitions connect/disconnect, successful unicast and broadcast packet delivery, balanced skb frees after all notifications, and increasing rx/tx stats without rx/tx error spikes.

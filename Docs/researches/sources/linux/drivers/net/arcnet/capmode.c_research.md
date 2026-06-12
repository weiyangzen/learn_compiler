# Research: sources/linux/drivers/net/arcnet/capmode.c

## Purpose
This file implements ARCnet CAP encapsulation, a raw-like mode that inserts a four-byte userspace cookie and reports transmit hardware acknowledgement status back to userspace.

## Important APIs/Data Structures
- `capmode_proto` is a `struct ArcProto` with receive, header build, transmit prepare, and ACK callbacks.
- `rx()` allocates an skb with extra cookie space and copies card data around the inserted cookie area.
- `prepare_tx()` skips the cookie before writing packet bytes to ARCnet card memory.
- `ack_tx()` creates an acknowledgement skb with protocol byte `0` and an ACK status value.

## Control Flow
Module init maps protocol IDs 1 through 8 to CAP mode when they still use the default protocol, updates broadcast/default/raw protocol pointers, and logs load. Receive reconstructs an skb that includes CAP cookie space for userspace. Transmit subtracts both hardware header and cookie size, writes protocol byte plus payload to card memory, and records the destination. On transmit completion, the ARCnet core calls `ack_tx()`, which clones relevant header/cookie data into a synthetic receive skb and frees the outgoing skb.

## Dependencies
The module depends on ARCnet core globals/helpers, skb allocation and copying, netdevice APIs, and `struct arc_cap` layout from ARCnet UAPI structures included via `arcdevice.h`.

## Integration Points
CAP mode is selected through ARCnet protocol map entries and interacts with the core's transmit ACK path. Userspace observes transmit status through the synthetic `ETH_P_ARCNET` packets emitted by `ack_tx()`.

## Risks
CAP mode deliberately exposes an extra cookie that is not transmitted on the wire, so byte offsets in receive/transmit must remain exact. It only maps protocols 1-8, which limits what traffic it receives. ACK skb allocation failure drops the status report but still frees the outgoing skb.

## Test/Build Signals
Build is controlled by `CONFIG_ARCNET_CAP`. Runtime signals include module load logging, CAP protocol debug messages showing cookie values, and userspace receipt of protocol-0 ACK packets with status 0, 1, or 2.

# Research: sources/linux/net/x25/x25_dev.c

## Purpose

`x25_dev.c` bridges lower-layer X.25 interface frames to the packet layer and sends packet-layer frames back to X.25-capable netdevices.

## Important APIs/Data Structures

- `x25_lapb_receive_frame()` is the packet receive callback registered for `ETH_P_X25`.
- `x25_receive_data()` dispatches link-control, socket, incoming-call, and forwarded data frames.
- `x25_establish_link()` sends an interface connect marker.
- `x25_send_frame()` prepends the X.25 interface data marker and transmits via `dev_queue_xmit()`.

## Control Flow

Received sk_buffs are copied, validated against `init_net`, and matched to an X.25 neighbour by device. Interface markers select data, connect, or disconnect handling. Data frames with LCI zero go to link control; frames for known sockets are processed immediately or queued on the socket backlog; call requests go to `x25_rx_call_request()`; unknown non-call traffic may be forwarded. Transmit paths prepend the one-byte interface control marker for `ARPHRD_X25` devices and queue the packet to the device.

## Dependencies

The file depends on `ETH_P_X25` packet delivery, ARPHRD_X25 netdevices, sk_buff manipulation, neighbour lookup/reference handling, socket lookup, receive state machines, forwarding helpers, and link control helpers.

## Integration Points

`af_x25.c` registers this file's receive callback in `x25_packet_type`. `x25_link.c` uses `x25_establish_link()` and `x25_send_frame()` for link restart and queued packet output. `x25_forward.c` and socket send paths ultimately transmit through `x25_transmit_link()` into this file.

## Risks

The receive path copies each incoming skb before processing, which has allocation-failure behavior. Unknown devices or malformed short packets are dropped. Backlog queuing depends on socket receive-buffer limits. The code only handles `ARPHRD_X25` in transmit paths, so other device types are ignored or dropped.

## Test/Build Signals

Useful signals are packet receive on `ETH_P_X25`, link connect/disconnect marker handling, incoming call dispatch, forwarding of unknown LCIs when enabled, and transmit frames carrying the expected one-byte X.25 interface marker.

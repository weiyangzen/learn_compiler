# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/cmsg.c

## Purpose
`flower/cmsg.c` implements Flower control-message allocation, TX helpers, and asynchronous RX dispatch. It is the runtime companion to the firmware control-message formats defined in `cmsg.h`.

## Important APIs/data structures
`nfp_flower_cmsg_alloc()` allocates a control SKB with `struct nfp_flower_cmsg_hdr`, version `NFP_FLOWER_CMSG_VER1`, and the requested type. `nfp_flower_cmsg_mac_repr_start()` and `nfp_flower_cmsg_mac_repr_add()` construct MAC representor inventory messages. `nfp_flower_cmsg_portmod()` sends link/MTU state, and `nfp_flower_cmsg_portreify()` notifies firmware that a representor exists or is being removed.

RX entry points are `nfp_flower_cmsg_rx()` and worker `nfp_flower_cmsg_process_rx()`. The Flower private state supplies high- and low-priority SKB queues plus `cmsg_work`.

## Control flow
TX helpers allocate a typed message, fill the payload, and send through `nfp_ctrl_tx()`. Port-mod messages include port ID, link bit, optional MTU-only flag, and MTU. Port-reify messages include port ID and existence bit.

RX first validates the control message version. Flow stats are processed immediately. MTU-only port-mod acknowledgements and port-reify acknowledgements are handled outside the workqueue to avoid RTNL conflicts. Tunnel-neighbor acks are ignored. Other messages are queued, with port-mod messages going to the high-priority queue.

The worker splices high-priority then low-priority queues into a local queue and processes each message. Port-mod RX updates carrier and firmware-provided MTU under RTNL. Merge hints look up two flow payloads and request a flow merge. Tunnel route/keepalive, QoS stats, and LAG config messages are dispatched to their subsystem handlers.

## Dependencies
This file depends on NFP app control-message allocation and TX, representor lookup, Flower private queues and wait queues, tunnel config handlers, QoS stats handlers, LAG retransmission handling, and flow merge helpers.

## Integration points
`app_flower.ctrl_msg_rx` points to `nfp_flower_cmsg_rx()`. Representor creation, open/stop, MTU changes, and cleanup use the TX helpers. Firmware-originated messages drive link state, route requests, active tunnel tracking, QoS stats, LAG sync, and optional flow merge hints.

## Risks
The workqueue queue length is capped by `NFP_FLOWER_WORKQ_MAX_SKBS`; overflow drops control messages. MTU ack matching relies on exact requested port and value in `app_priv->mtu_conf`. Merge hints are advisory, but invalid host context lookup or memory failure prevents the optimization. Messages stored by LAG retransmission are intentionally not consumed by the generic worker, so ownership depends on `skb_stored`.

## Test/build signals
Runtime signals include warnings for invalid versions, unknown control types, unknown ports, malformed merge hints, queue overflow, and flow merge memory failures. Functional tests should cover port-mod link/MTU updates, MTU ack wakeups, reify ack wakeups, immediate stats handling, queued low/high priority ordering, and LAG message storage.

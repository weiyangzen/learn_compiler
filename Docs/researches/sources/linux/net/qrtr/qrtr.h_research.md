# Research: sources/linux/net/qrtr/qrtr.h

## Purpose
Declares the internal QRTR endpoint API shared by the socket core, nameservice, and transport drivers. It is the narrow contract that lets SMD, MHI, and TUN transports plug into AF_QIPCRTR routing.

## Important APIs/Data Structures
- `QRTR_EP_NID_AUTO` requests automatic endpoint node id assignment.
- `struct qrtr_endpoint` contains an `xmit()` callback supplied by a transport and a private `struct qrtr_node *node` owned by the core.
- `qrtr_endpoint_register()` attaches a transport endpoint to the router.
- `qrtr_endpoint_unregister()` detaches an endpoint and notifies local control sockets.
- `qrtr_endpoint_post()` submits received wire bytes to the QRTR core.
- `qrtr_ns_init()` and `qrtr_ns_remove()` start and stop the nameservice.

## Control Flow
Transports allocate their private wrapper, initialize `qrtr_endpoint::xmit`, register the endpoint, pass inbound packets to `qrtr_endpoint_post()`, and unregister during teardown. The QRTR core calls `xmit()` for outbound packets and transfers skb ownership to the transport.

## Dependencies
Depends only on basic Linux types and forward-declared skbuffs in this header, while implementations depend on `af_qrtr.c` and `ns.c`.

## Integration Points
Included by `af_qrtr.c`, `ns.c`, `smd.c`, `mhi.c`, and `tun.c`. The comments define skb ownership expectations for all transport callbacks, which is the key integration rule.

## Risks
The `node` member is private but visible in the struct, so transports must not manipulate it. Misunderstanding `xmit()` skb ownership would cause leaks or double frees. Endpoint unregister must be paired with register before freeing transport memory.

## Test/Build Signals
Build signals are exported symbol consistency for modular transports and no header dependency cycles. Runtime signals include successful endpoint registration with automatic ids, inbound packet posting, outbound callback invocation, and clean unregister under active traffic.

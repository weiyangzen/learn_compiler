# Research: sources/linux/include/xen/interface/io/xs_wire.h

## Purpose
`xs_wire.h` defines the wire protocol between XenStore clients and the XenStore daemon, including request types, socket message header layout, ring-page layout, path limits, server feature bits, and error representation.

## Important APIs/data structures
- `enum xsd_sockmsg_type` lists XenStore operations such as `XS_READ`, `XS_WRITE`, `XS_WATCH`, transactions, domain introduce/release, and watch events.
- `struct xsd_sockmsg` is the fixed request/response header containing `type`, `req_id`, `tx_id`, and payload `len`.
- `struct xsd_errors` maps errno values to portable error strings.
- `struct xenstore_domain_interface` defines the inter-domain shared rings, producer/consumer indexes, feature bitmap, connection state, and error field.
- Limits include `XENSTORE_RING_SIZE`, `XENSTORE_PAYLOAD_MAX`, and path length caps.

## Control flow
A client writes an `xsd_sockmsg` plus payload to the request ring or socket, advances producer indexes, and waits for a matching response with the same request id. Watch notifications arrive asynchronously as `XS_WATCH_EVENT`. Transactions use `XS_TRANSACTION_START` and `XS_TRANSACTION_END` with nonzero transaction ids. Ring reconnects use the `connection` field when the server advertises reconnection support.

## Dependencies
The header depends on fixed-width integer types and errno names being visible to consumers. It is included by Linux XenStore/XenBus support and must match XenStore daemon protocol expectations.

## Integration points
Linux `xenbus.h` exposes higher-level directory/read/write/watch APIs on top of this protocol. The shared page is referenced from Xen start information and signaled with the XenStore event channel.

## Risks
Producer/consumer index corruption can cause communication failure or `XENSTORE_ERROR_RINGIDX`. Payloads over `XENSTORE_PAYLOAD_MAX` are protocol violations. Error strings rather than numeric errno values require exact string mapping.

## Test/build signals
Build coverage comes from XenBus and XenStore users. Runtime signals include successful XenStore reads/writes, delivered watch callbacks, valid ring index progression, and `connection == XENSTORE_CONNECTED` with `error == XENSTORE_ERROR_NONE`.

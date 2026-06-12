# Research: sources/linux/include/xen/interface/io/pvcalls.h

## Purpose
This header defines the Xen pvcalls socket-call protocol, allowing a guest frontend to request socket operations from a backend and exchange stream data over flexible rings.

## Important APIs/Data Structures
`XENBUS_FUNCTIONS_CALLS` advertises support for socket, connect, release, bind, listen, accept, and poll. `struct pvcalls_data_intf` defines data-ring indexes, error fields, ring order, and grant references. `DEFINE_XEN_FLEX_RING(pvcalls)` creates byte-ring helpers. Command constants are `PVCALLS_SOCKET`, `PVCALLS_CONNECT`, `PVCALLS_RELEASE`, `PVCALLS_BIND`, `PVCALLS_LISTEN`, `PVCALLS_ACCEPT`, and `PVCALLS_POLL`. Request/response packets are `xen_pvcalls_request` and `xen_pvcalls_response`, with dummy union members enforcing stable size. `DEFINE_RING_TYPES(xen_pvcalls, ...)` creates the control ring.

## Control Flow
The frontend sends socket control requests with a `req_id`; backend replies with matching `req_id`, command, return code, and any new socket ID. Connect and accept set up a data ring through a grant reference and event channel. Data movement then uses the flexible ring indexed by `pvcalls_data_intf`.

## Dependencies
It includes `linux/net.h`, `ring.h`, and `grant_table.h`. It relies on event channels, grant references, and flexible-ring helper requirements from `ring.h`.

## Integration Points
It integrates with XenBus feature publication, backend socket services, control rings, and per-connection data rings. Address fields are fixed 28-byte buffers with explicit length values.

## Risks
The protocol carries socket addresses as raw bytes, so `len` and address-family interpretation must match backend expectations. Dummy members are ABI guards and should not be removed. Data-ring error indexes need consistent interpretation by both sides.

## Test/Build Signals
Build signals include request/response size stability and ring macro expansion. Runtime tests should cover all commands, failed backend returns, connect/accept data-ring setup, address length validation, and ring wrap-around.

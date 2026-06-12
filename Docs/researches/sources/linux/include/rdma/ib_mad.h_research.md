# Research: sources/linux/include/rdma/ib_mad.h

## Purpose
`ib_mad.h` defines InfiniBand and OPA Management Datagram constants, wire structures, registration objects, send/receive buffers, and MAD agent APIs. It is the core management-message interface for subnet, performance, SA, CM, and vendor management traffic.

## Important APIs/Data Structures
- Constants define management base/class versions, classes, methods, statuses, RMPP types/statuses, QP0/QP1 values, P_Key defaults, notice types, and MAD data sizes.
- Wire structures include `ib_mad_hdr`, `ib_rmpp_hdr`, `ib_sa_hdr`, `ib_mad`, `opa_mad`, RMPP MAD variants, `ib_sa_mad`, `ib_vendor_mad`, class port info, OPA class port info, and notice attributes.
- `struct ib_mad_agent` tracks registration, QP, callbacks, context, TID prefix, security list entry, port, RMPP version, and SMP permission.
- Send/receive state is represented by `ib_mad_send_buf`, `ib_mad_send_wc`, `ib_mad_recv_buf`, and `ib_mad_recv_wc`.
- APIs register/unregister agents, post/modify/cancel sends, allocate/free send MADs, free received MADs, query RMPP support and offsets, fetch RMPP segments, and test response MADs.

## Control Flow
A client registers a MAD agent for a device port and QP type, optionally with unsolicited receive filters. It allocates a send buffer, fills the MAD payload, posts it, and receives completion through the send handler. Incoming MADs arrive through the receive handler; the client must return receive buffers with `ib_free_recv_mad()`. RMPP helpers segment or reassemble larger transfers.

## Dependencies
The header depends on Linux lists, `rdma/ib_verbs.h`, and user MAD ABI constants from `uapi/rdma/ib_user_mad.h`.

## Integration Points
MAD services are used by SA, SMI, PMA, CM, vendor agents, and user MAD access. The class and attribute constants align multiple RDMA management protocols on shared send/receive infrastructure.

## Risks
MAD layouts are wire ABI and many structures must remain packed/aligned exactly. RMPP requires correct header length, segment size, payload length, timeout, and retry handling. Callback ownership rules require clients to free send and receive buffers through the correct APIs. QP0/QP1 differences affect P_Key handling and SMP permissions.

## Test/Build Signals
Build signals include RDMA management modules compiling. Runtime signals include agent registration, solicited and unsolicited receive delivery, RMPP transfers, timeout/retry completion, user MAD interoperability, and valid class port info field manipulation.

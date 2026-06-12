# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs.h

## Purpose

This public header defines the external RTRS client and server APIs. It exposes opaque session/context handles, connection event callbacks, request submission/completion contracts, session query attributes, server callbacks, response helpers, and address conversion helpers for upper-layer kernel modules.

## Important APIs/Data Structures

- Client link events are `RTRS_CLT_LINK_EV_RECONNECTED` and `RTRS_CLT_LINK_EV_DISCONNECTED`.
- `struct rtrs_addr` carries optional source and required destination `sockaddr_storage` pointers for a path.
- `struct rtrs_clt_ops` supplies client private data and a link-event callback.
- Client lifecycle is `rtrs_clt_open()` and `rtrs_clt_close()`.
- Permit lifecycle is `rtrs_clt_get_permit()` and `rtrs_clt_put_permit()`, with wait mode from `enum wait_type` and connection type from `enum rtrs_clt_con_type`.
- `struct rtrs_clt_req_ops` supplies a per-request completion callback, and `rtrs_clt_request()` submits a read or write RDMA operation.
- `rtrs_clt_rdma_cq_direct()` lets callers poll a direct CQ, and `rtrs_clt_query()` returns `struct rtrs_attrs`.
- Server link events are `RTRS_SRV_LINK_EV_CONNECTED` and `RTRS_SRV_LINK_EV_DISCONNECTED`.
- `struct rtrs_srv_ops` supplies server `rdma_ev()` and `link_ev()` callbacks.
- Server lifecycle and response APIs are `rtrs_srv_open()`, `rtrs_srv_close()`, `rtrs_srv_resp_rdma()`, `rtrs_srv_set_sess_priv()`, `rtrs_srv_get_path_name()`, and `rtrs_srv_get_queue_depth()`.
- Address helpers are `rtrs_addr_to_sockaddr()`, `sockaddr_to_str()`, and `rtrs_addr_to_str()`.

## Control Flow

- A client user parses or supplies paths, opens a session with callbacks, obtains a permit for each operation, submits a request, receives asynchronous completion through `conf_fn`, then returns the permit.
- Client reads request server-to-client data transfer into the supplied SG list; client writes transfer the supplied SG data to the server.
- A server user opens a context on a port, receives link events as sessions connect/disconnect, receives each RDMA request through `rdma_ev()`, and completes it with `rtrs_srv_resp_rdma()`.
- Server `rdma_ev()` receives an operation id, data buffer, data length, user control payload, and control length; for reads, the server fills the data buffer before responding.
- Query helpers let clients and servers expose negotiated queue depth and size limits to their upper layers.

## Dependencies

- Includes Linux socket and scatterlist headers.
- Uses kernel `kvec`, `scatterlist`, sockaddr storage, and fixed-width integer types through included kernel headers.
- Opaque structs are implemented privately in `rtrs-clt.h`, `rtrs-srv.h`, and their C files.

## Integration Points

- Upper-layer storage modules, such as RNBD components, use this header instead of private RTRS headers.
- Client and server modules export the functions declared here.
- Address helpers connect module/user configuration strings with RDMA CM sockaddr setup and sysfs formatting.
- The request and server callback contracts define how upper layers provide control messages, data SG lists, and asynchronous completions.

## Risks

- The API is asynchronous: successful `rtrs_clt_request()` means submission, not completion; callers must keep request resources valid until `conf_fn`.
- Permits must be returned exactly once by callers after request completion or submission failure handling; leaks throttle the whole session.
- `rtrs_srv_resp_rdma()` must be called for server operations that are accepted by the upper layer; otherwise server close can wait on in-flight references.
- `rtrs_clt_query()` only succeeds when at least one path is connected; callers must handle `-ECOMM`.
- `pathname` restrictions are enforced in the implementations, so upper layers should avoid `/` and `.` in names.

## Test/Build Signals

- Build signal: upper-layer modules can include this header without private RTRS definitions.
- Client signal: open/query/request/close flows compile and callbacks fire with the original private pointer.
- Server signal: open/listen/callback/respond/close flows compile and link events bracket active sessions.
- Address signal: configuration strings can be parsed into `struct rtrs_addr` and formatted back for diagnostics.

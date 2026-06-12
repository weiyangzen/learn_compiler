# Research: sources/linux/include/net/9p/client.h

## Purpose
This header defines the Linux 9P client-side state machine and high-level RPC API. It manages negotiated client options, transport state, request slots, fid references, mount/session options, and file operation helpers exposed to the 9P filesystem layer.

## Important APIs and Data Structures
`struct p9_client` stores negotiated `msize`, protocol version, transport module/instance, connection status, fcall cache, transport options, active fid idr, active request idr, and client name. `struct p9_req_t` tracks a request/response pair, status, transport error, waitqueue, and refcount. Mount parsing structures include `p9_client_opts`, `p9_fd_opts`, `p9_rdma_opts`, `p9_session_opts`, and `v9fs_context`. `struct p9_fid` represents a file server handle with refcounting helpers `p9_fid_get()` and `p9_fid_put()`. The API includes client create/destroy/disconnect, attach/walk/open/create/read/write/readdir/stat/setattr/lock/xattr/readlink operations, request lookup/refcounting, parsing helpers, and init/exit.

## Control Flow
Mount code creates a client from an fs context, negotiates protocol options through a transport, attaches to the server, and obtains fids. VFS operations call the `p9_client_*` RPC helpers, which allocate requests, send them through the selected transport, wait for completion, parse fcalls, and update fid/request references. `p9_fid_put()` sends clunk when the final reference drops.

## Dependencies
The header depends on UTS name limits, IDR, tracepoint declarations, 9P protocol definitions, transport definitions, fs context, credentials, iov iterators, refcounting, and optional fscache fields.

## Integration Points
It connects the v9fs filesystem layer to net/9p transports and the protocol definitions in `9p.h`. It also integrates with tracepoints for fid reference tracking and netfs writeback through `p9_client_write_subreq()`.

## Risks
Request and fid reference counts are central; missing puts leak server fids or request slots, while premature drops can clunk active fids. Disconnect and hung states must be respected by transports and callers. Protocol-version checks are required before using dotu/dotl-only operations.

## Test and Build Signals
Build signals require net/9p client support and selected transports. Runtime signals include mount option display, attach/walk/open/read/write/readdir/stat flows, fid tracepoint balance, clunk on final put, disconnect handling, xattr/readlink operations, and correct behavior across legacy, 9P2000.u, and 9P2000.L servers.

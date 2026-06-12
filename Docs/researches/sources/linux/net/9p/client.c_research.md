# Research: sources/linux/net/9p/client.c

## Purpose
This file implements the 9P client RPC engine and exported client-side filesystem operations. It manages client creation, protocol version negotiation, request tags, fids, request/response waiting, error handling, zero-copy I/O, and high-level 9P operations.

## Important APIs/data structures
- `struct p9_client` owns transport state, protocol version, msize, request IDR, fid IDR, and fcall cache.
- `struct p9_req_t` represents one tagged request with transmit/receive fcalls, status, refcount, and waitqueue.
- `p9_client_create()` and `p9_client_destroy()` manage client lifecycle.
- `p9_client_rpc()` and `p9_client_zc_rpc()` are the central synchronous request paths.
- `p9_tag_alloc()`, `p9_tag_lookup()`, and `p9_req_put()` manage request tag lifetime.
- Exported operations include attach, walk, open, create, read/write, stat/getattr, setattr, rename, xattr, readdir, mkdir/mknod, locks, readlink, clunk, and remove.

## Control flow
Client creation applies mount options, gets or autoloads a transport, creates transport state, bounds `msize`, negotiates TVERSION, and creates a usercopy fcall cache. A normal RPC allocates a tagged request, encodes a PDU with `protocol.c`, submits it through `trans_mod->request`, waits for callback status, optionally sends TFLUSH on interrupt, parses errors, and returns the request for the caller to decode. The zero-copy path uses `trans_mod->zc_request` and header-sized inline PDUs. High-level operations follow a repeated pattern: log, issue a typed RPC with a format string, decode the response with `p9pdu_readf()`, update fid/qid/iounit state, and drop the request reference. Fid allocation uses an IDR and refcount; clunk/remove destroy or release fids according to server outcome.

## Dependencies
The file depends on `net/9p/client.h`, `net/9p/transport.h`, `protocol.h`, tracepoints, IDR, waitqueues, slab caches, fs_context options, iov_iter/netfs helpers, and transport callbacks.

## Integration points
V9FS uses the exported client operations to implement filesystem methods. Transport modules call `p9_client_cb()` and may use `p9_tag_lookup()`. `mod.c` initializes the request cache through `p9_client_init()` and destroys it on unload.

## Risks
Request lifetime is subtle because refs are shared between caller, writer/transport, and receive callback under `SLAB_TYPESAFE_BY_RCU`. Interrupt handling temporarily clears and recalculates signal state and can race with late responses. Zero-copy paths must revert iterators correctly on errors. Server-supplied error codes and sizes are validated, but malformed PDUs still need robust testing. Fid leaks can occur after interrupted clunk retries.

## Test/build signals
Build requires core 9P, trace events, and transport definitions. Runtime tests should cover version negotiation, each transport, interrupted RPC flush, disconnect states, read/write with and without zero-copy, malformed server replies, fid create/destroy leak checks, and all exported filesystem operations used by v9fs.

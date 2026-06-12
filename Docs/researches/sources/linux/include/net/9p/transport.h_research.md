# Research: sources/linux/include/net/9p/transport.h

## Purpose
This header defines the pluggable transport interface for the Linux 9P client. It lets FD, TCP, RDMA, virtio, or other transports register a common operations table with the 9P core.

## Important APIs and Data Structures
Transport defaults include reserved-port ranges, FD/TCP port 564, RDMA port 5640, queue depths, and timeout. `struct p9_trans_module` stores list linkage, transport name, maximum message size, response-buffer pooling flag, default flag, vmalloc-buffer support, module owner, and callbacks for create, close, request, cancel, cancelled, zero-copy request, and option display. Public helpers register/unregister transports, look up by name, get the default transport, and release a transport reference. `MODULE_ALIAS_9P()` defines module aliases.

## Control Flow
A transport module declares a `p9_trans_module`, registers it during module init, and unregisters on exit. Client creation selects a transport by mount option or default lookup, calls `create()`, sends requests through `request()` or `zc_request()`, cancels as needed, and calls `close()` during teardown. Transport module references are released with `v9fs_put_trans()`.

## Dependencies
The header depends on Linux module support and the 9P client/request types declared elsewhere. It references `struct fs_context`, `seq_file`, and `iov_iter` through the transport callback signatures.

## Integration Points
It sits between `p9_client` request management and concrete transport implementations. Mount option display, zero-copy I/O, cancellation semantics, and buffer allocation strategy are all negotiated through this table.

## Risks
Transport callbacks must honor request lifecycle and cancellation rules or clients can wait forever or receive late replies after cancellation. `supports_vmalloc` and `pooled_rbuffers` affect buffer sizing and memory assumptions. Default transport selection depends on registration order and flags.

## Test and Build Signals
Build coverage requires at least one 9P transport module. Runtime signals include transport registration/lookup, default selection, mount option display, request/response flow, cancellation races, zero-copy read/write where implemented, and clean unregister with no clients holding stale module references.

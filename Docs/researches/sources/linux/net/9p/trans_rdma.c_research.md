# Research: sources/linux/net/9p/trans_rdma.c

## Purpose
`trans_rdma.c` implements the 9P RDMA transport. It maps each 9P request/reply pair onto RDMA send and receive work requests and registers the transport as `rdma`.

## Important APIs and Data Structures
`struct p9_trans_rdma` holds the RDMA connection state machine, RDMA CM ID, protection domain, queue pair, completion queue, queue-depth semaphores, mount options, an `excess_rc` counter for unmatched receive contexts, and connection-management completion state.

`struct p9_rdma_context` is attached to an RDMA completion queue entry and stores the DMA address plus either the sent `p9_req_t` or a receive `p9_fcall`. The `p9_rdma_trans` module advertises pooled receive buffers and disables vmalloc buffer support.

## Control Flow
`rdma_create_trans()` allocates transport state from parsed mount options, creates an RDMA CM ID, optionally binds a privileged port, resolves the peer address and route, allocates CQ/PD/QP, and calls `rdma_connect()`. `p9_cm_event_handler()` advances the state machine through address resolved, route resolved, and connected, and marks the client disconnected on most error events.

`rdma_request()` first posts a receive buffer for the expected reply unless an earlier error left an excess posted receive. It then maps the transmit buffer, waits for send queue capacity, marks the request sent, and posts an RDMA send. `recv_done()` unmaps the reply buffer, parses the 9P tag, attaches the completed receive buffer to the matching request, and calls `p9_client_cb()`. `send_done()` unmaps the transmit DMA mapping, releases send queue capacity, and drops the request reference.

## Dependencies
The file depends on the RDMA CM and IB verbs APIs (`rdma_create_id`, `rdma_resolve_addr`, `rdma_create_qp`, `ib_post_recv`, `ib_post_send`, DMA map/unmap helpers), plus 9P client tag lookup and callback APIs.

## Integration Points
The transport is registered with `v9fs_register_trans(&p9_rdma_trans)`. It consumes parsed 9P RDMA mount options from `struct v9fs_context`, reports non-default options through `p9_rdma_show_options()`, and uses the 9P request lifecycle for tags, reference counts, status changes, and callbacks.

## Risks
The major correctness risks are receive-buffer accounting and DMA lifetime. If a receive is posted but the matching send fails, `excess_rc` must prevent receive queue overflow on later requests. Completion handlers trust that DMA mappings and request references remain valid until CQ completion. Connection-management failures collapse to `-ENOTCONN`, which is simple but can hide the precise setup failure.

## Test and Build Signals
Build signals include enabling the 9P RDMA transport and RDMA core support, then checking `MODULE_ALIAS_9P("rdma")`. Runtime tests should cover successful RDMA mounts, mount option reporting for `port`, `sq`, `rq`, `timeout`, and `privport`, queue exhaustion paths, interrupted waits, duplicate or malformed replies, and disconnect handling.

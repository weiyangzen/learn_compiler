# Research: sources/linux/drivers/net/ethernet/google/gve/gve_tx_dqo.c

## Purpose
Implements the GVE DQO transmit path for skb, XDP frame, and AF_XDP traffic. It allocates DQO TX rings, posts packet/context descriptors, manages optional QPL copy buffers versus raw DMA addressing, rings queue doorbells, and consumes TX completion descriptors.

## Important APIs/Data Structures
Public entry points include `gve_tx_alloc_rings_dqo`, `gve_tx_free_rings_dqo`, `gve_tx_start_ring_dqo`, `gve_tx_stop_ring_dqo`, `gve_tx_dqo`, `gve_features_check_dqo`, `gve_clean_tx_done_dqo`, `gve_tx_poll_dqo`, `gve_xdp_xmit_dqo`, `gve_xdp_poll_dqo`, `gve_xsk_tx_poll_dqo`, and `gve_xdp_tx_flush_dqo`. Central state lives in `struct gve_tx_ring`, `struct gve_tx_pending_packet_dqo`, DQO packet/general/TSO descriptors, completion descriptors, QPL buffer free lists, pending-packet free lists, and XSK reorder queues.

## Control Flow
Allocation builds per-ring descriptor memory, completion queues, queue resources, pending-packet pools, and optional QPL buffers. Normal skb transmit computes descriptor requirements, maybe stops the netdev queue, allocates a pending packet, emits optional TSO context plus general metadata, maps or copies buffers, updates the tail, and rings the doorbell unless xmit batching defers it. Completion polling walks generation-guarded completion descriptors, updates hardware head cache, handles packet/miss/reinjection completions, frees DMA/QPL resources, advances BQL accounting, reaps timed-out reinjections, processes XSK completions in order, and wakes stopped queues.

## Dependencies
Depends on GVE core/admin/DQO definitions, notify blocks and NAPI from `gve_utils`, DMA mapping APIs, skb/GSO helpers, XDP and AF_XDP helpers, atomic/list state, and netdev queue/BQL accounting.

## Integration Points
Registered by the GVE netdev transmit operations and NAPI poll path. It shares notify blocks with RX/TX interrupt handling, uses admin-allocated queue resources, reports stats through the GVE ring statistics fields, and cooperates with XDP TX queues derived from RX queue ids.

## Risks
Correctness hinges on descriptor count calculations, generation bit handling, memory barriers between TX and completion contexts, and timeout handling for miss/reinjection completions. QPL free-list stealing and pending-packet free lists use atomics and can corrupt resources if indexes or ownership rules drift. XSK completion ordering is sensitive because hardware completions may not match socket completion order.

## Test/Build Signals
Builds when the GVE driver is compiled with DQO support and the referenced DQO structures are available. Runtime signals include successful queue allocation, `netdev_tx_completed_queue` progress, absence of invalid completion tag ratelimits, XDP/AF_XDP TX completion counts, and no TX timeout or dropped-packet growth under stress.

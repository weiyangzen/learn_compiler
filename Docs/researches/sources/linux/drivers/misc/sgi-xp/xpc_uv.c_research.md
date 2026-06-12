# Research: sources/linux/drivers/misc/sgi-xp/xpc_uv.c

## Purpose
`xpc_uv.c` is the UV architecture implementation for SGI Cross Partition Communication. It provides the `xpc_arch_operations` backend that creates GRU message queues, sends partition activation and channel-control messages, tracks remote heartbeats, and transports XPC channel payloads between UV partitions.

## Important APIs/Data Structures
The main exported surface is `xpc_init_uv()` and `xpc_exit_uv()`, which install `xpc_arch_ops_uv` and allocate/free the activation and notify GRU queues. Key structures are `struct xpc_gru_mq_uv`, `struct xpc_partition_uv`, `struct xpc_channel_uv`, `struct xpc_activate_mq_*_uv`, `struct xpc_notify_mq_msg_uv`, `struct gru_message_queue_desc`, and the local FIFO helpers `xpc_fifo_head_uv`/`xpc_fifo_entry_uv`. The module parameter `xpc_mq_node` selects the NUMA node for message-queue allocation.

## Control Flow
Initialization validates the notify header size, selects a node, allocates activation and notify GRU message queues with UV BIOS watchlists and IRQs, then exposes the UV operation table. Activation IRQ processing drains `xpc_activate_mq_uv`, validates partition ids, updates remote activation state, converts incoming activate/deactivate/channel-control messages into local partition or channel manager wakeups, and frees GRU messages. Notify IRQ processing drains `xpc_notify_mq_uv`, routes messages to connected channels, treats zero-size messages as ACKs, queues received payloads, and wakes delivery threads or channel management. Payload send allocates a send slot, records optional completion callbacks, sends through the cached remote notify queue descriptor, and frees or notifies on ACK/disconnect.

## Dependencies
This file depends on UV platform services (`uv_bios_mq_watchlist_alloc/free`, `uv_setup_irq`, `uv_gpa`, UV pnode/nasid helpers), GRU services (`gru_create_message_queue`, `gru_send_message_gpa`, `gru_get_next_message`), and common XPC/XP state from `xpc.h` and `xp.h`. It also uses Linux IRQ, NUMA allocation, mutex/spinlock, waitqueue, page allocation, and remote memory protection/copy helpers.

## Integration Points
`xpc_arch_ops_uv` is consumed by the common XPC layer for partition setup, heartbeat handling, channel setup, channel-control messages, message send/receive, and disconnect notification. GRU message queues integrate with UV BIOS interrupt routing. Remote queue descriptors are copied with `xp_remote_memcpy()` and cached per partition/channel for later sends. The activation waitqueue and channel manager are notified through common XPC wakeup helpers.

## Risks
The file has complex lock ordering across partition locks, channel locks, cached descriptor mutexes, and GRU IRQ paths. Several comments flag retry behavior and stale-state questions, especially around GRU queue-full/congestion loops and activation state synchronization. Remote descriptors can be invalidated asynchronously, so the cached descriptor flag must be carefully maintained. Message slot number wrap and ACK handling rely on modulo arithmetic and BUG checks. `xpc_init_mq_node()` passes `nid` into a parameter named `cpu`, so node/cpu assumptions are a sensitive area.

## Test/Build Signals
Build coverage requires a UV/GRU-capable configuration with the SGI XP/XPC code enabled. Runtime signals include successful UV-only `xpc_init_uv()`, allocation of activation/notify GRU queues, valid activation/notify IRQ delivery, partition activation/deactivation, channel open/close handshakes, payload ACKs, and absence of GRU send errors or `BUG_ON()` assertions under partition churn.

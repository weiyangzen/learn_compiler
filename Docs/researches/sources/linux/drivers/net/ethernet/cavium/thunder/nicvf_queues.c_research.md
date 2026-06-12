# Research: sources/linux/drivers/net/ethernet/cavium/thunder/nicvf_queues.c

## Purpose
This file implements the Cavium Thunder NIC VF queue engine support used by `nicvf_main.c`. It allocates and frees queue descriptor memory, populates receive buffer descriptor rings, configures receive, completion, send, and RBDR hardware registers, builds transmit descriptors for normal, TSO, timestamped, and XDP packets, converts receive buffer pointers into SKBs, manages interrupt masks, and updates queue-level statistics and CQE error counters.

## Important APIs/Data Structures
- `nicvf_set_qset_resources` allocates `struct queue_set` and chooses default RQ/SQ/CQ/RBDR counts and lengths.
- `nicvf_config_data_transfer` is the high-level enable/disable sequence for queue resources and hardware programming.
- `nicvf_qset_config`, `nicvf_cmp_queue_config`, `nicvf_sq_enable`, and `nicvf_sq_disable` program queue-set, CQ, and SQ state.
- `struct q_desc_mem` stores coherent DMA allocation details for descriptor rings.
- `struct rbdr`, `struct rcv_queue`, `struct cmp_queue`, `struct snd_queue`, and `struct queue_set` are defined in `nicvf_queues.h` and are initialized, configured, and reclaimed here.
- TX APIs include `nicvf_sq_append_skb`, `nicvf_xdp_sq_append_pkt`, `nicvf_xdp_sq_doorbell`, `nicvf_put_sq_desc`, `nicvf_sq_free_used_descs`, and `nicvf_unmap_sndq_buffers`.
- RX APIs include `nicvf_get_rcv_skb`, `nicvf_rbdr_task`, and `nicvf_rbdr_work`.
- Interrupt APIs include `nicvf_enable_intr`, `nicvf_disable_intr`, `nicvf_clear_intr`, and `nicvf_is_intr_enabled`.

## Control Flow
Queue setup starts with `nicvf_set_qset_resources`, which creates the queue-set object, sizes one RBDR, up to eight RQs and SQs based on online CPUs, a matching number of CQs, and default ring lengths. `nicvf_config_data_transfer(true)` allocates resources, configures SQs, CQs, RBDRs, and RQs in that order, then resets stats. Disable reverses the programming order, reclaims hardware queues, frees DMA resources, and resets counters.

Receive buffer setup allocates coherent RBDR descriptors, chooses page-cache sizing based on XDP mode, maps receive buffers, writes DMA addresses into RBDR descriptors, and rings the RBDR doorbell. RBDR refill runs first in tasklet context with `GFP_ATOMIC`; if allocation fails, delayed work retries with `GFP_KERNEL`. Page recycling differs by XDP mode: XDP uses one buffer per page and batched page references, while non-XDP can place multiple receive buffers in a page.

Transmit setup allocates coherent SQ descriptors, skb tracking arrays, optional XDP page arrays, and per-entry TSO header DMA storage. `nicvf_sq_append_skb` computes the required subdescriptor count, reserves ring entries, builds a header subdescriptor, maps the linear and fragment data as gather subdescriptors, handles software TSO when hardware TSO is unavailable, adds a dummy CQE notification descriptor for T88 hardware TSO, and rings the SQ doorbell. XDP TX uses a fixed header plus one gather descriptor and defers the hardware doorbell until CQ processing calls `nicvf_xdp_sq_doorbell`.

Receive completion handling in `nicvf_get_rcv_skb` decodes buffer lengths and pointers from a CQE, translates IOVA to physical address, unmaps buffers, builds an SKB around the first buffer, and attaches later buffers as fragments. Interrupt control converts abstract interrupt types to register masks and writes VF enable/clear registers. Error handlers map RX and TX CQE status opcodes to per-CPU driver statistics.

## Dependencies
- Internal headers `nic_reg.h`, `nic.h`, `q_struct.h`, and `nicvf_queues.h`.
- Register accessors and mailbox send path from `nicvf_main.c`.
- Linux DMA coherent/page mapping APIs, page reference APIs, SKB helpers, TSO helpers, XDP RX queue registration, NAPI-related constants, netdevice TX queue APIs, tasklets, delayed work, and IOMMU translation.
- PF mailbox support for RQ/SQ/QS configuration, receive queue sync, and counter reset messages.

## Integration Points
- `nicvf_main.c` calls this file during probe/open/stop, TX submission, RX completion, feature toggles, interrupt handling, CQ error recovery, and stats collection.
- Descriptor formats from `q_struct.h` are written directly into coherent DMA rings consumed by NIC hardware.
- Queue constants and ring structures from `nicvf_queues.h` define the public contract between queue and main driver code.
- PF mailbox configuration joins local queue register programming with global NIC routing, backpressure, drop thresholds, and queue-set assignment.
- XDP integration relies on per-RQ `xdp_rxq_info`, page recycling, and special XDP SQ bookkeeping.

## Risks
- Descriptor DMA memory must satisfy hardware alignment and size encoding requirements; bad sizing or alignment would corrupt queue operation.
- RBDR reclaim/free walks hardware head/tail values and page-cache references; off-by-one or stale pointer handling can leak pages, double-unmap DMA, or free active receive buffers.
- The XDP page recycling path intentionally optimizes page reference updates and depends on exact reference-count invariants.
- `nicvf_rollback_sq_desc` always restores `free_cnt` atomically and is used only on non-XDP TX paths; introducing XDP rollback through it would be wrong.
- CQ/SQ/RBDR reset and polling order is hardware-sensitive, especially around FIFO fail states and pending receive pipeline data.
- CQE layout differs for pass1 silicon, and `nicvf_get_rcv_skb` relies on `hw_tso` as the discriminator for buffer pointer offsets.

## Test/Build Signals
- Compile coverage should include normal NIC VF builds with `q_struct.h`, `nicvf_queues.h`, and `nicvf_main.c` together.
- Runtime signals include successful open/stop cycles, RBDR refill without allocation loops, CQ interrupt/NAPI progress, TX descriptor reclamation, no DMA mapping errors under scatter-gather/TSO traffic, and stable stats updates.
- Feature tests should exercise software TSO, hardware TSO, T88 dummy CQE cleanup, XDP attach and XDP_TX, multi-fragment RX, VLAN stripping toggles, CQ error recovery, RBDR threshold interrupts, and queue reset/reopen.

# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_rx.c

## Purpose
`hinic_rx.c` implements the logical Rx queue data path for HiNIC. It allocates and maps receive skbs, posts RQ WQEs, handles Rx interrupts and NAPI polling, decodes CQEs, performs checksum/VLAN/LRO handling, builds jumbo packets, updates queue statistics, and cleans resources.

## Important APIs/Data Structures
Public functions are `hinic_rxq_get_stats`, `hinic_init_rxq`, and `hinic_clean_rxq`. Core static helpers include `rx_alloc_skb`, `rx_alloc_pkts`, `rxq_recv`, `rx_recv_jumbo_pkt`, `rx_poll`, `rx_irq`, `rx_request_irq`, and `free_all_rx_skbs`. It uses `struct hinic_rxq`, `struct hinic_rq`, `struct hinic_rq_wqe`, `struct hinic_rq_cqe`, `struct hinic_sge`, and skb APIs. Statistics are protected with `u64_stats_sync`.

## Control Flow
Initialization assigns the netdev/RQ, initializes stats, allocates an IRQ name, pre-posts Rx buffers, and requests the queue IRQ after adding NAPI. Buffer posting maps skb data for DMA, fills an SGE, obtains an RQ WQE, prepares/writes it, then updates PI after a write memory barrier. On interrupt, MSI-X is disabled for PFs, the interrupt count is updated, and NAPI is scheduled. NAPI reads completed WQEs/CQEs until budget or replenish threshold, unmaps DMA, marks checksums, assembles jumbo chains, returns WQEs, applies VLAN acceleration, passes packets to GRO, clears CQE status, replenishes buffers, and re-enables MSI-X when complete.

## Dependencies
It depends on Linux networking, DMA, interrupt, skb, prefetch, cpumask, VLAN, and barrier APIs. Internal dependencies include common SGE helpers, hardware WQE/WQ/QP/device headers, Rx header, and device-private structures.

## Integration Points
`hinic_main.c` creates and destroys Rx queues. QP/RQ helpers provide WQE operations and hardware PI updates. Port feature configuration controls checksum, VLAN, and LRO behavior observed here. Loopback test state in `struct hinic_dev` is sampled during receive.

## Risks
DMA ownership and barriers are critical: CQE `rx_done` must be observed before packet length, and WQEs must be written before PI update. `rx_alloc_pkts` currently sets SGE length from `skb->len`, which is zero for a fresh skb in this file and depends on lower helpers or firmware expectations to use the posted buffer correctly. Jumbo assembly must consume exactly the required WQEs. Interrupt masking differs for PF and VF.

## Test/Build Signals
Signals include build success, Rx IRQ request and affinity setup, `ip link` receive traffic, GRO/LRO behavior, checksum offload stats, VLAN tag receive, jumbo frame receive, buffer replenishment under load, and leak-free close/open cycles.

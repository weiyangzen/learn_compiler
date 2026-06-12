# Research: sources/linux/drivers/net/ethernet/cavium/thunder/nicvf_queues.h

## Purpose
This header defines the queue model shared by the NIC VF main driver and queue implementation. It supplies queue-count limits, interrupt vector ranges, default ring sizes and thresholds, descriptor alignment constraints, CQE error enums, queue statistics structures, queue/ring state structures, descriptor access macros, IOVA translation helper, and prototypes for queue, TX, RX, interrupt, stats, and error-handling functions.

## Important APIs/Data Structures
- Queue limits include `MAX_QUEUE_SET`, `MAX_RCV_QUEUES_PER_QS`, `MAX_RCV_BUF_DESC_RINGS_PER_QS`, `MAX_SND_QUEUES_PER_QS`, and `MAX_CMP_QUEUES_PER_QS`.
- Interrupt vector IDs and iterators define CQ, SQ, RBDR, misc, and queue-set error vector ranges.
- Ring size constants define RBDR, send queue, and completion queue scale encodings plus derived default lengths.
- Threshold constants define SQ free thresholds, CQ coalescing thresholds, RBDR refill thresholds, and receive queue RED/backpressure levels.
- `struct q_desc_mem` records descriptor DMA allocation metadata, including aligned and original base addresses.
- `struct rbdr`, `struct rcv_queue`, `struct cmp_queue`, `struct snd_queue`, and `struct queue_set` model all hardware queue resources in a VF queue set.
- `GET_RBDR_DESC`, `GET_SQ_DESC`, and `GET_CQ_DESC` cast ring bases into the descriptor formats defined in `q_struct.h`.
- `nicvf_iova_to_phys` abstracts IOMMU translation for receive buffer pointer handling.

## Control Flow
The header itself has no runtime flow, but it determines how the queue code is organized. `nicvf_main.c` allocates a queue set and uses the prototypes here to configure data transfer, enable interrupts, transmit SKBs, process RX buffers, and update stats. `nicvf_queues.c` fills the structures during resource allocation, then updates ring head/tail counters, descriptor memory, and per-queue stats as packets move through the hardware.

## Dependencies
- Linux `netdevice.h`, `iommu.h`, and XDP support.
- `q_struct.h` for hardware descriptor and queue configuration bitfield structures.
- `struct nicvf` from the included driver context through function prototypes and the inline IOVA helper.

## Integration Points
- `nicvf_main.c` includes this header for queue operations, interrupt control, queue count decisions, CQ error masks, and descriptor-level CQE error checks.
- `nicvf_queues.c` is the primary implementation of the prototypes and the sole writer of most queue structure fields.
- Hardware register programming uses these constants with offsets from `nic_reg.h`.
- XDP uses `struct xdp_rxq_info` embedded in each receive queue and XDP-specific fields in `struct rbdr` and `struct snd_queue`.

## Risks
- The default queue lengths and descriptor sizes are hardware ABI values; changing them without corresponding register encoding changes can break DMA rings.
- The interrupt vector ranges are positional and must match PCI MSI-X vector assignment in `nicvf_main.c`.
- `NICVF_ALIGNED_ADDR` and the alignment constants are assumed by descriptor DMA allocation; misalignment can make hardware reject rings.
- Structures are cacheline-aligned and shared with hot RX/TX paths; layout changes can affect performance and false sharing.
- `nicvf_iova_to_phys` returns the DMA address unchanged without an IOMMU domain, so callers must know whether a DMA address is directly physical.

## Test/Build Signals
- Build success of both `nicvf_main.c` and `nicvf_queues.c` is the primary compile signal because this header defines their shared contract.
- Runtime validation should show correct MSI-X vector registration, queue count sizing, descriptor ring setup, interrupt enable/disable behavior, RX buffer conversion with and without IOMMU, XDP RX queue registration, and stats update paths.

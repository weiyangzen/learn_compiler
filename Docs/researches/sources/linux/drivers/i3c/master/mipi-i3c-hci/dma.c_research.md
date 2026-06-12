# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/dma.c

## Purpose
This file implements the DMA/ring-header transport backend for MIPI I3C HCI. It queues command descriptors into coherent command rings, collects response descriptors from response rings, handles DMA-mapped payload buffers, and processes IBI status/data rings.

## Important APIs/Data Structures
`struct hci_rh_data` models one ring header bundle with command, response, IBI status, and IBI data memory plus ring pointers and completion state. `struct hci_rings_data` owns all ring headers and the DMA-capable system device. `struct hci_dma_dev_ibi_data` stores per-device IBI pool and max length. The exported `mipi_i3c_hci_dma` `hci_io_ops` table supplies init, cleanup, queue/dequeue, error handling, IRQ, IBI, suspend, and resume hooks.

## Control Flow
Initialization selects a DMA-capable parent/grandparent device, discovers ring-header offsets, allocates coherent command/response/status rings, maps IBI data memory, then enables each ring. Queueing maps transfer payloads, writes descriptor words and data buffer descriptors into ring entries, records back-pointers to `hci_xfer`, and advances the hardware enqueue pointer. IRQ handling scans ring status, processes IBI-ready events, completes transfer responses, and completes ring-operation waits. Dequeue aborts a running ring if needed, replaces pending entries with no-op commands, unmaps payloads, and restarts the ring.

## Dependencies
The backend depends on DMA mapping APIs, PCI device detection, I3C generic IBI pools, MMIO access, `hci.h`, `cmd.h`, and `ibi.h`.

## Integration Points
`core.c` chooses this backend when RHS registers exist and DMA mode can be selected. `cmd_v1.c` and `cmd_v2.c` determine whether two or four command descriptor words are written. IBI processing maps target addresses to I3C devices via `i3c_hci_addr_to_dev()`.

## Risks
The implementation currently uses one transfer ring and one IBI ring despite hardware allowing more. Ring abort failure is critical because hardware may still own memory. Read transfers with IOMMU and non-word-aligned lengths need bounce handling. IBI payloads are copied out of ring chunks because chunk wrap and slot lifetime make zero-copy unsafe.

## Test/Build Signals
Build signals include DMA API and HCI backend compilation. Runtime signals include DMA ring discovery logs, successful coherent allocation, transfer completions with matching TIDs, correct unmapping on success and abort, IBI delivery from ring chunks, and no leaks after suspend/resume cleanup.

# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_tx.h

## Purpose
Defines transmit-side descriptor formats, scatter/gather metadata, offload flags, per-queue state, and statistics for the Octeon EP VF driver.

## Important APIs/Data Structures
- Send status constants: `IQ_SEND_OK`, `IQ_SEND_STOP`, and `IQ_SEND_FAILED`.
- Buffer type constants distinguish linear and scatter/gather network packets.
- `struct octep_vf_tx_sglist_desc` describes the hardware SGLIST entry: four lengths and four DMA pointers.
- `struct octep_vf_tx_buffer` tracks an SKB, DMA address, SGLIST pointer/DMA address, and gather flag for completion cleanup.
- `struct octep_vf_iq_stats` and `struct octep_vf_iface_tx_stats` provide queue and interface TX counters.
- `struct octep_vf_iq` is the input queue state for descriptor rings, buffer metadata, SGLIST memory, MMIO doorbell/count registers, indices, thresholds, and netdev queue integration.
- `struct octep_vf_instr_hdr`, `struct tx_mdata`, and `struct octep_vf_tx_desc_hw` define the 64-byte hardware TX instruction layout.

## Control Flow
This file is structural. `octep_vf_tx.c` allocates arrays of these descriptors and per-descriptor buffer metadata; transmit paths populate descriptor header, DMA pointer, and optional offload metadata before ringing the doorbell; completion paths use `octep_vf_tx_buffer` to unmap and free SKBs.

## Dependencies
Depends on kernel networking types (`struct sk_buff`, `MAX_SKB_FRAGS`, `struct netdev_queue`), DMA address types, and bit helpers. The queue structure references `struct octep_vf_device`.

## Integration Points
The descriptor layout must match hardware configured in the ring register headers. Offload flags are shared with transmit packet preparation code and firmware capabilities. Netdev queue pointers support Linux TX queue wake/reset behavior.

## Risks
- Static size assertions protect the hardware ABI; changes to bitfields or structure packing can corrupt descriptors.
- SGLIST length indexing must match hardware ordering, especially because four segments share one descriptor.
- Offload metadata must align with firmware expectations for checksum and TSO behavior.

## Test/Build Signals
Compile-time assertions validate descriptor sizes. Runtime signals include successful TX queue setup, packet transmission for linear and fragmented SKBs, queue wake after completions, correct TX checksum/TSO offload, and clean DMA unmap during teardown.

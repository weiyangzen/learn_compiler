# Research: sources/linux/drivers/dma/fsl-dpaa2-qdma/dpaa2-qdma.h

## Purpose
This header defines the in-memory descriptor formats, channel/runtime state, and driver-private structures for the NXP DPAA2 qDMA DMAEngine driver. It is the contract shared by the DMAEngine-facing implementation and the lower-level DPDMAI/DPAA2 I/O integration code.

## Important APIs/Data Structures
- `struct dpaa2_qdma_sd_d` models the source/destination stride descriptor words consumed by hardware.
- The various `QDMA_*`, `QMAN_FD_*`, and `QMAN_FL_*` macros encode frame-descriptor and frame-list flags used when building enqueue requests.
- `struct dpaa2_qdma_chan` is the per-channel runtime object. It embeds `virt_dma_chan`, the queue lock, DMA pools for frame descriptors/lists/stride descriptors, and used/free completion-descriptor lists.
- `struct dpaa2_qdma_comp` is the software submission/completion object. It tracks DMA addresses and virtual pointers for the frame descriptor, frame list, source/destination descriptors, owning channel, and `virt_dma_desc`.
- `struct dpaa2_qdma_engine` is the top-level DMAEngine object, with the DMAEngine core object, fixed channel array, descriptor accounting, and a pointer to DPAA2-private state.
- `struct dpaa2_qdma_priv` and `struct dpaa2_qdma_priv_per_prio` hold Management Complex and DPIO-facing state: MC portal handle, DPDMAI attributes, queue attributes, DPIO notification context, response stores, and FQIDs.
- `soc_fixup_tuning[]` is a small SoC-matching table used to select a descriptor write-type workaround.

## Control Flow
The header enables a specific runtime flow:
1. Probe creates `dpaa2_qdma_priv` and `dpaa2_qdma_engine`.
2. Per-channel setup initializes `dpaa2_qdma_chan` objects and their completion lists.
3. Submission allocates or reuses `dpaa2_qdma_comp` objects, fills their FD/FL/SDD buffers, and attaches them to virt-dma.
4. Completion callbacks use the stored DMA addresses and list nodes in `dpaa2_qdma_comp` to match returned notifications back to the owning `virt_dma_desc`.

## Dependencies
- Depends on DPAA2 frame descriptor/frame list and DPIO types brought in by the implementation C file.
- Depends on `virt-dma` for `struct virt_dma_chan` and `struct virt_dma_desc`.
- Depends on `dpdmai.h` for queue-attribute and DPDMAI object types referenced inside `struct dpaa2_qdma_priv`.

## Integration Points
- Included by `dpaa2-qdma.c` to share channel, engine, and descriptor definitions.
- Bridges the DMAEngine layer with the Management Complex command layer by embedding DPDMAI queue attributes and MC state inside `struct dpaa2_qdma_priv`.
- Encodes the fixed `NUM_CH` policy and the per-priority DPIO notification organization used by the implementation.

## Risks
- The driver uses multiple small DMA pools and several address-bearing objects per transfer; any mismatch between these struct layouts and the hardware’s expected frame-descriptor format would break enqueue/completion.
- The fixed-size arrays (`NUM_CH`, `DPDMAI_MAX_QUEUE_NUM`) assume hardware limits remain within these definitions.
- The packed bitfield layout in `struct dpaa2_qdma_sd_d` is hardware-facing and therefore sensitive to compiler/layout assumptions.

## Test/Build Signals
- Build integrity is signaled by successful compilation of `dpaa2-qdma.c` against these definitions.
- Runtime signals include successful DMA-pool allocation, correct frame-descriptor construction, and completion matching using `fd_bus_addr`, `fl_bus_addr`, and `desc_bus_addr`.

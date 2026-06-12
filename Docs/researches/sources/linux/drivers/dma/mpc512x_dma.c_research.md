# Research: sources/linux/drivers/dma/mpc512x_dma.c

## Purpose
This file implements the Freescale MPC512x/MPC8308 DMA controller as a dmaengine provider for memcpy and limited slave SG transfers. It manages per-channel pools of software descriptors backed by hardware TCDs, chains active descriptors into hardware scatter/gather sequences, and reports hardware error detail through a tasklet.

## Important APIs/data structures
- `struct mpc_dma`: controller-wide state containing the exported dmaengine device, tasklet, mapped register blocks, on-chip TCD area, IRQs, channel array, SoC flavor flag, and latched error status.
- `struct mpc_dma_chan`: per-channel lists (`free`, `prepared`, `queued`, `active`, `completed`), hardware TCD pool pointers, peripheral transfer settings, and a lock.
- `struct mpc_dma_desc`: software descriptor containing the public async descriptor, a private TCD pointer, error state, list node, and a `will_access_peripheral` flag.
- `struct mpc_dma_tcd` and `struct mpc_dma_regs`: hardware descriptor/register layouts mirrored in C bitfields/structs.
- Major entry points: `mpc_dma_prep_memcpy`, `mpc_dma_prep_slave_sg`, `mpc_dma_device_config`, `mpc_dma_tx_submit`, `mpc_dma_issue_pending`, `mpc_dma_device_terminate_all`, `mpc_dma_alloc/free_chan_resources`.

## Control flow
- Probe allocates controller state, maps one or two IRQs depending on SoC, maps registers, requests IRQs, initializes all channel list heads and locks, sets up the tasklet, programs controller arbitration/interrupt routing defaults, registers the dmaengine device, and optionally registers OF DMA lookup.
- `mpc_dma_alloc_chan_resources()` allocates a coherent array of TCDs plus a matching software descriptor array for one channel, then enables error interrupts for that channel.
- `mpc_dma_prep_memcpy()` takes a free descriptor, chooses the largest mutually aligned transfer width supported by the SoC, fills a one-shot TCD, and puts the descriptor onto the `prepared` list.
- `mpc_dma_prep_slave_sg()` only accepts `sg_len == 1` and slave directions. It validates configured peripheral addresses, widths, and alignment, then prepares one descriptor for a peripheral transfer.
- `mpc_dma_tx_submit()` moves a prepared descriptor into the queued list, assigns a cookie, and immediately starts execution if the channel was idle.
- `mpc_dma_execute()` moves one or more queued descriptors to the active list, chaining them through `dlast_sga/e_sg` for memory-only sequences or allowing only a single peripheral descriptor in the active set. It then writes the first TCD into the hardware channel slot and starts the transfer through software start or external request enable depending on SoC and transfer type.
- IRQ top half latches the global error status, processes active/completed/error bits per channel through `mpc_dma_irq_process()`, moves finished active descriptors to completed, starts more queued work, and schedules the tasklet.
- The tasklet prints detailed hardware error information from `dmaes`, invokes callbacks and dependencies for completed descriptors, and moves them back to the free list while updating `completed_cookie`.
- `mpc_dma_device_terminate_all()` disables channel requests and moves prepared/queued/active descriptors back to free.
- Remove unregisters OF lookup and dmaengine state, frees IRQs and IRQ mappings, and kills the tasklet.

## Dependencies
- Linux dmaengine, OF DMA, coherent DMA allocation, and Freescale-specific register semantics.
- DT matches `"fsl,mpc5121-dma"` and `"fsl,mpc8308-dma"`.
- Uses direct MMIO and big-endian accessors (`in_be32`, `out_be32`, `out_8`).

## Integration points
- Registers `DMA_MEMCPY` and `DMA_SLAVE` capabilities.
- Uses OF numeric channel translation via `of_dma_xlate_by_chan_id`.
- Peripheral-transfer configuration is supplied through standard `dma_slave_config`, but functionality is intentionally limited to one SG element and aligned chunk sizes.
- SoC-specific behavior is integrated through `is_mpc8308`, affecting supported widths, IRQ topology, register availability, and start semantics.

## Risks
- Slave SG support is intentionally incomplete: any `sg_len != 1` request is rejected.
- `mpc_dma_execute()` mixes queue coalescing and peripheral isolation rules; future changes that ignore `will_access_peripheral` could break request-line driven transfers.
- Error reporting is deferred to the tasklet, so immediate client-visible failure semantics rely on descriptor `error` state and callback timing.
- The hardware TCD layout is represented with C bitfields, which can be compiler- and endianness-sensitive if reused outside the intended kernel environment.
- `issue_pending()` is a no-op because submission starts work immediately; clients assuming delayed launch semantics may be surprised.

## Test/build signals
- The file comment explicitly notes memcpy testing via `dmatest`, which is the strongest in-source runtime signal.
- Good validation targets include:
  - aligned and misaligned memcpy size selection
  - MPC512x vs MPC8308 probe/init differences
  - single-element slave transfers in both directions
  - error reporting via forced bad addresses
  - queueing multiple memcpy descriptors into one active chain

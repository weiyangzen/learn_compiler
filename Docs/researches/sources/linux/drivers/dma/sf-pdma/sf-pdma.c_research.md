# Research: sources/linux/drivers/dma/sf-pdma/sf-pdma.c

## Purpose
This file implements the SiFive Platform DMA driver as a DMAengine memcpy provider. It sets up per-channel register views, programs one active descriptor per hardware channel, handles completion and error IRQs with retry logic, and exposes the controller through OF DMA and DMAengine registration.

## Important APIs/Data Structures
- `struct sf_pdma` is the controller object holding the DMAengine device, MMIO base, transfer-type policy bits, channel count, and flexible array of channels.
- `struct sf_pdma_chan` from the header tracks one hardware channel: current descriptor, locks, tasklets, register pointers, retry/error state, IRQ numbers, and virtual-channel object.
- `struct sf_pdma_desc` stores programmed transfer type, size, source/destination addresses, transfer direction, and the `virt_dma_desc`.
- DMAengine entry points are `sf_pdma_alloc_chan_resources()`, `sf_pdma_free_chan_resources()`, `sf_pdma_prep_dma_memcpy()`, `sf_pdma_tx_status()`, `sf_pdma_terminate_all()`, and `sf_pdma_issue_pending()`.
- IRQ helpers `sf_pdma_done_isr()` and `sf_pdma_err_isr()` defer work to `sf_pdma_donebh_tasklet()` and `sf_pdma_errbh_tasklet()`.

## Control Flow
- `sf_pdma_probe()` reads `dma-channels` or defaults to four channels, allocates the controller object, sets default transfer-type flags, applies OF match quirks, maps registers, installs IRQs, initializes each channel, advertises DMAengine capabilities, registers the DMAengine device, and registers an OF DMA controller.
- `sf_pdma_setup_chans()` builds the register pointer table for each channel, initializes locks and tasklets, claims virtual-channel support, and clears the channel control register.
- `sf_pdma_alloc_chan_resources()` initializes cookies and writes the claim bit to the hardware control register; `sf_pdma_free_chan_resources()` and `sf_pdma_terminate_all()` stop hardware, clear the current descriptor, and free queued virtual descriptors.
- `sf_pdma_prep_dma_memcpy()` validates source/destination/length, allocates a descriptor, fills transfer parameters, and prepares it via `vchan_tx_prep()`.
- `sf_pdma_issue_pending()` starts execution only when no descriptor is active, using the first issued virtual descriptor and `sf_pdma_xfer_desc()` to write type/size/addresses to hardware and set run/done/error interrupt enable bits.
- `sf_pdma_done_isr()` acknowledges DONE, checks the residue register, and either schedules the completion tasklet or rewrites the current descriptor for the remaining bytes if the hardware only partially completed the request.
- `sf_pdma_donebh_tasklet()` completes the cookie, advances to the next issued descriptor, and starts it if available.
- `sf_pdma_err_isr()` acknowledges ERR and schedules `sf_pdma_errbh_tasklet()`, which retries once by re-enabling the request or invokes the client callback on unrecoverable failure.

## Dependencies
- Depends on `sf-pdma.h`, DMAengine core, `virt-dma`, OF DMA support, MMIO APIs, and platform IRQ resources.
- Uses DT match data to apply a strict-ordering quirk for the `microchip,mpfs-pdma` compatible.
- Requires 64-bit register reads/writes synthesized with local `readq()`/`writeq()` fallbacks when the architecture lacks native helpers.

## Integration Points
- Exposes `DMA_MEMCPY` capability and supports channel lookup through `of_dma_xlate_by_chan_id`.
- Ties build-time enablement to `CONFIG_SF_PDMA` and runtime binding to `sifive,fu540-c000-pdma`, `sifive,pdma0`, or `microchip,mpfs-pdma`.
- Uses descriptor reuse semantics from DMAengine (`descriptor_reuse = true`) and virtual-channel infrastructure for queueing.

## Risks
- The driver only handles memcpy despite carrying some slave-config plumbing; clients expecting full slave-DMA behavior will not find matching prep operations here.
- Error recovery is deliberately shallow: one retry (`MAX_RETRY`) then callback-based failure, with no descriptor reconstruction beyond re-enabling the hardware request.
- Completion depends on the residue register to detect partial progress; incorrect hardware residue semantics would cause address/size rewriting bugs on retry/continuation.
- Channel state is split across `chan->lock` and `chan->vchan.lock`, so error/completion races need careful maintenance.

## Test/Build Signals
- Build signal: registered by `subsys_initcall(sf_pdma_init)` with module-exit support and built through `CONFIG_SF_PDMA`.
- Runtime signal: successful probe needs a register resource, `dma-channels` within the supported maximum, and two IRQs per channel.
- Functional signals include DMAengine registration, OF DMA controller registration, correct claim/run bits in `PDMA_CTRL`, and done/error IRQ handling that drains the virtual descriptor queue.


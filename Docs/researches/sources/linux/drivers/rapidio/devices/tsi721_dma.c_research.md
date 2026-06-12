# Research: sources/linux/drivers/rapidio/devices/tsi721_dma.c

## Purpose
This file provides DMAEngine support for the Tsi721 RapidIO bridge. It exposes selected Tsi721 BDMA channels as private slave DMA channels for RapidIO NREAD and NWRITE-family transfers, manages hardware descriptor rings and status FIFOs, maps DMAEngine requests onto Tsi721 descriptors, handles channel interrupts through tasklets, and registers/unregisters the DMA device embedded in the Tsi721 mport.

## Important APIs and Data Structures
- Module parameters `dma_desc_per_channel`, `dma_txqueue_sz`, and `dma_sel` size descriptor rings, transaction queues, and selectable DMA channels.
- `struct tsi721_bdma_chan` tracks one hardware DMA channel: registers, descriptor ring, status FIFO, DMAEngine channel, software transaction descriptors, queues, active transaction, lock, tasklet, and active flag.
- `struct tsi721_tx_desc` wraps `dma_async_tx_descriptor` with RapidIO destination ID, 66-bit address pieces, request type, SG list, remaining SG length, and status.
- DMAEngine callbacks include `tsi721_alloc_chan_resources()`, `tsi721_free_chan_resources()`, `tsi721_tx_status()`, `tsi721_issue_pending()`, `tsi721_prep_rio_sg()`, and `tsi721_terminate_all()`.
- Driver entry points called from `tsi721.c` are `tsi721_register_dma()`, `tsi721_unregister_dma()`, `tsi721_dma_stop_all()`, and `tsi721_bdma_handler()`.

## Control Flow
`tsi721_register_dma()` initializes all selected BDMA channels except the maintenance channel, attaches them to `mport->dma.channels`, sets DMA capabilities, installs DMAEngine callbacks, and calls `dma_async_device_register()`. Channel resources are allocated lazily in `tsi721_alloc_chan_resources()`, which initializes the hardware descriptor ring and status FIFO, allocates software transaction descriptors, initializes cookies, marks the channel active, and enables interrupts.

Clients prepare transfers through `tsi721_prep_rio_sg()`, which validates the SG list and direction, maps RapidIO write methods to Tsi721 request types, removes a descriptor from the free list, fills RapidIO metadata, and returns its async descriptor. `tsi721_tx_submit()` assigns a cookie, queues the descriptor, and calls `tsi721_advance_work()`. The advance path submits SG entries into the hardware BD ring with `tsi721_submit_sg()`, merging contiguous SG entries where possible, then starts the channel by updating the DMA write count.

Interrupts arrive either through `tsi721_bdma_handler()` from the shared Tsi721 interrupt path or through the MSI-X `tsi721_bdma_msix()` handler. Both schedule a high-priority tasklet. `tsi721_dma_tasklet()` reads and clears channel interrupts, reinitializes aborted channels on errors, clears status FIFO entries, completes cookies and callbacks when all SG entries are done, continues partially submitted SG lists, advances queued work, and re-enables channel interrupts. Termination waits for idle, marks queued and active transactions as errors, and returns descriptors to the free list. Unregister stops all selected channels, unregisters the DMA device, kills tasklets, frees descriptors/status FIFOs, and removes channels from the device list.

## Dependencies
The implementation depends on DMAEngine internals and public APIs, RapidIO DMA extension types, PCI DMA mapping, interrupts/MSI, tasklets, scatterlists, spinlocks, and Tsi721 register/descriptor definitions from `tsi721.h`. It is compiled into the Tsi721 mport composite object only when `CONFIG_RAPIDIO_DMA_ENGINE` is enabled.

## Integration Points
The mport character device uses `rio_request_mport_dma()` and `rio_dma_prep_xfer()` to reach these channels. `tsi721.c` calls registration during mport setup, dispatches shared BDMA interrupts to `tsi721_bdma_handler()`, stops DMA on shutdown, and unregisters DMA on remove. DMA capabilities reported by `tsi721_query_mport()` depend on this support being present.

## Risks
- Hardware descriptor ring fullness is handled by partial SG submission and continuation after interrupts; bugs can stall active transfers.
- `tsi721_terminate_all()` busy-waits for idle and has disabled code for forced suspend, so a stuck channel can delay termination.
- Error recovery reinitializes channel registers and status FIFOs; if recovery fails, descriptors may complete with errors but hardware state may remain questionable.
- The file includes `../../dma/dmaengine.h`, an internal header, so it is sensitive to DMAEngine internal API changes.
- The maintenance DMA channel is intentionally excluded; selection masks must not expose it for data transfers.
- Callback invocation happens outside some locks on success but error paths differ, so request lifetime must be handled carefully by clients.

## Test and Build Signals
Build tests require `CONFIG_RAPIDIO_DMA_ENGINE` and should cover MSI-X and non-MSI-X interrupt modes. Runtime tests should allocate/free channel resources repeatedly, submit read and write SG transfers, test contiguous SG merge behavior, force descriptor-ring wrap, exercise async callbacks and cookie status, terminate active and queued transfers, remove the PCI driver with active channels, and validate that channel selection excludes `TSI721_DMACH_MAINT`.

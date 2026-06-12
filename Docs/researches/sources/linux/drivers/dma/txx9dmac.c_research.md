# Research: sources/linux/drivers/dma/txx9dmac.c

## Purpose
This file implements the TXx9 SoC DMA controller runtime logic. It supports both a controller-level platform device and per-channel platform devices, handles 32-bit and 64-bit register layouts, provides DMAengine memcpy and slave SG operations, manages chained hardware descriptors, and recovers from controller/channel interrupt and descriptor error conditions.

## Important APIs/data structures
- `struct txx9dmac_chan` and `struct txx9dmac_dev` from the companion header provide channel-local queues, tasklets, MMIO pointers, and controller-wide state.
- `struct txx9dmac_desc` is the software/hardware descriptor carrier; descriptors may have child descriptors linked through `tx_list` to represent multi-block transfers.
- DMAengine hooks: `txx9dmac_prep_dma_memcpy`, `txx9dmac_prep_slave_sg`, `txx9dmac_tx_submit`, `txx9dmac_issue_pending`, `txx9dmac_tx_status`, `txx9dmac_terminate_all`, `txx9dmac_alloc_chan_resources`, and `txx9dmac_free_chan_resources`.
- Register access helpers abstract 32-bit versus 64-bit DMAC register formats, especially `CHAR`, `CCR`, `CSR`, and the master `MCR`.
- Interrupt handlers/tasklets exist both per-channel (`txx9dmac_chan_interrupt`, `txx9dmac_chan_tasklet`) and controller-wide (`txx9dmac_interrupt`, `txx9dmac_tasklet`) depending on platform wiring.

## Control flow
Controller probe maps the shared register bank, forces the DMA block off, optionally installs a controller IRQ, configures `MCR`, and stores controller metadata such as descriptor size and 64-bit register mode. Channel probe then creates a separate `dma_device` per channel, sets either memcpy or slave capability depending on platform data, resets channel registers, and registers the channel with DMAengine. Descriptor preparation allocates or reuses `txx9dmac_desc` objects, fills hardware fields, chains multiple descriptors through `CHAR`, and marks the last link for interrupt generation when requested. `txx9dmac_tx_submit()` only queues work; `txx9dmac_issue_pending()` scans the active chain for progress, starts queued chains on idle channels, and on SMP-capable hardware dynamically appends queued chains to currently running ones. Interrupt tasklets call `txx9dmac_scan_descriptors()`, which compares the hardware chain pointer against software queue state, completes fully retired descriptors, and routes abnormal chain completion to `txx9dmac_handle_error()`.

## Dependencies
- Linux DMAengine, scatterlist, DMA mapping, MMIO, tasklet, platform-driver, and PM infrastructure.
- Definitions from `txx9dmac.h`, plus `asm/txx9/dmac.h` register constants and platform data types.
- Relies on async-tx callback/dependency helpers through `dmaengine.h`.

## Integration points
- Exposes per-channel `dma_device` instances rather than one aggregated device.
- Integrates with TXx9 platform data to decide which channel is public memcpy versus private slave DMA, and whether 64-bit registers exist.
- Registers two platform drivers: `"txx9dmac"` for the controller and `"txx9dmac-chan"` for channels.

## Risks
- Error recovery is best-effort: `txx9dmac_handle_error()` logs loudly, completes the bad descriptor as if successful, and tries to restart, so upper layers may not see a hard failure.
- The descriptor/chaining logic depends on subtle hardware differences such as simple-chain support and `SMPCHN`; wrong platform metadata can corrupt runtime behavior.
- Resource management asserts hard invariants with `BUG_ON()` in several paths, so unexpected queue state becomes a kernel crash rather than a graceful failure.
- No PM-aware queue draining exists beyond reprogramming `MCR` during suspend/resume.

## Test/build signals
- Build signal: the file supplies both `module_init`/`module_exit` registration and PM callbacks, so configuration/build errors would surface at driver registration time.
- Runtime signal: verbose debug output exists around descriptor queueing, starts, interrupts, and abnormal completions.
- Functional signal: memcpy channels should advertise `DMA_MEMCPY`; slave channels should advertise `DMA_SLAVE|DMA_PRIVATE` and require channel-private `txx9dmac_slave` configuration.

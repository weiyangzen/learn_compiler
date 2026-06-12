# Research: sources/linux/drivers/dma/timb_dma.c

## Purpose
This file implements the Timberdale FPGA DMAengine driver as a platform DMA controller. It exposes slave DMA channels, builds Timberdale-specific 8-byte hardware descriptor records from scatterlists, drives RX/TX register blocks, and translates hardware completion interrupts into DMAengine cookie completion and callbacks.

## Important APIs/data structures
- `struct timb_dma_desc`: software descriptor wrapper containing the DMAengine transaction descriptor, a DMA-mapped descriptor byte array, and an `interrupt` policy bit.
- `struct timb_dma_chan`: per-channel state with `active_list`, `queue`, `free_list`, a direction, descriptor sizing metadata, and a spinlock protecting queue state.
- `struct timb_dma`: controller-wide state with the exported `struct dma_device`, MMIO base, and a tasklet used as the IRQ bottom half.
- DMAengine hooks: `td_alloc_chan_resources`, `td_free_chan_resources`, `td_tx_status`, `td_issue_pending`, `td_prep_slave_sg`, and `td_terminate_all`.
- Hardware helpers: `td_fill_desc()` serializes SG entries into Timberdale descriptor bytes, `__td_start_dma()` programs channel registers, and `__td_finish()` completes/unmaps the active descriptor.

## Control flow
Probe allocates the controller object, maps MMIO, enables 32-bit addressing, clears interrupts, installs the shared IRQ, initializes channel objects from platform data, and registers the DMAengine device. Client preparation goes through `td_prep_slave_sg()`, which checks direction, pulls an ACKed free descriptor, fills its descriptor list from the SG array, and syncs it for device access. Submission via `td_tx_submit()` either starts the transfer immediately or appends it to the per-channel queue. Completion is handled in two paths: `td_issue_pending()` can poll/ack an already-finished transfer, while the normal path is `td_irq()` disabling controller interrupts and scheduling `td_tasklet()`. The tasklet acks interrupt bits, calls `__td_finish()` for each completed active descriptor, optionally starts the next queued descriptor, and then restores the interrupt mask.

## Dependencies
- Linux DMAengine core and cookie/callback helpers from `dmaengine.h`.
- DMA mapping APIs for descriptor buffers.
- Platform data from `<linux/timb_dma.h>` for channel count, direction, descriptor counts, and bytes-per-line configuration.
- Platform device, IRQ, MMIO, and tasklet infrastructure.

## Integration points
- Registers a `dma_device` with `DMA_SLAVE` and `DMA_PRIVATE` capabilities.
- Depends on board/platform code to provide `struct timb_dma_platform_data` and to model RX/TX channels correctly.
- Uses `dma_async_device_register()` so DMAengine clients can request these channels and submit slave SG transactions.

## Risks
- The driver assumes TX transfers do not need an explicit stop path; `__td_finish()` only disables RX, so TX abort semantics are limited.
- `td_prep_slave_sg()` rejects SG elements larger than `USHRT_MAX` or not word-aligned, which can surprise clients if constraints are not documented externally.
- Channel discovery depends on platform data parity rules for RX/TX channels; mismatches fail probe.
- No residue accounting beyond cookie status, so clients needing fine-grained progress do not get it.

## Test/build signals
- Build signal: the file is a standalone platform DMA driver with `module_platform_driver(td_driver)` and standard module metadata.
- Runtime signal: probe logs platform-data or registration failures early, and descriptor preparation emits errors for invalid SG geometry.
- Functional signal: successful interrupt flow should move descriptors from `active_list` to `free_list` and invoke DMAengine callbacks.

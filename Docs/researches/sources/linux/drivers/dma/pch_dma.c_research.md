# Research: sources/linux/drivers/dma/pch_dma.c

## Purpose
This file implements the PCI DMA engine driver for Intel EG20T / LAPIS ML72xx/ML78xx PCH DMA controllers. It serves slave SG transfers by allocating DMA-pool-backed descriptors, programming either one-shot or scatter-gather channel registers, and driving progress through a tasklet-based interrupt path.

## Important APIs and Data Structures
- `struct pch_dma_desc_regs`: hardware descriptor register image with device address, memory address, size, and next field.
- `struct pch_dma_desc`: software descriptor carrying register image, `dma_async_tx_descriptor`, queue node, and a `tx_list` for chained SG children.
- `struct pch_dma_chan`: per-channel state including embedded `dma_chan`, MMIO window for that channel, transfer direction, tasklet, error flag, lock, and active/queued/free descriptor lists.
- `struct pch_dma`: controller state with registered `dma_device`, MMIO base, descriptor DMA pool, cached suspend/resume register images, and up to 12 channels.
- `pd_prep_slave_sg()`: builds a chain of pool-allocated descriptors from an SG list and slave register/width configuration.
- `pd_tx_submit()`: starts the descriptor immediately if the channel is idle or queues it otherwise.
- `pdc_tasklet()`: handles completion/error processing on an idle channel by advancing work or recovering from a bad descriptor.
- `pd_irq()`: inspects status registers, marks per-channel error state, schedules tasklets, and clears interrupt bits.
- `pch_dma_probe()`: enables the PCI device, maps MMIO, requests IRQ, creates the descriptor pool, initializes channels, and registers the DMA engine.

## Control Flow
- Probe enables the PCI device, requests BAR regions, sets a 32-bit DMA mask, maps MMIO, requests a shared IRQ, creates a DMA pool for descriptors, initializes per-channel lists/tasklets, assigns channel MMIO pointers, and registers a `DMA_SLAVE`/`DMA_PRIVATE` `dma_device`.
- Channel resource allocation verifies the channel is idle, preallocates `init_nr_desc_per_channel` descriptors into the free list, initializes cookies, and enables interrupts for that channel.
- Slave SG preparation resolves the peripheral register address from `chan->private` (`struct pch_dma_slave`), sets channel direction bits in the global registers, and consumes free descriptors. Each SG segment becomes one descriptor with width validation and a `next` field that either links to the next child descriptor or ends with/without interrupt.
- `pd_tx_submit()` puts the descriptor directly on the active list and starts hardware when the channel is idle; otherwise it queues it.
- `pdc_dostart()` decides between one-shot mode and SG mode depending on whether the root descriptor has chained children. For SG it writes the DMA address of the first descriptor to the channel’s `NEXT` register.
- The IRQ handler reads both status registers, identifies channels with pending IRQ or error, marks `err_status` as needed, schedules per-channel tasklets, and acknowledges the status bits.
- In the tasklet, if an error bit was latched it removes the bad active descriptor, restarts remaining queued work, logs a critical error, and completes the bad chain. Otherwise it advances normal work by completing the front active descriptor and optionally starting the next one.
- Termination disables the channel mode, splices active and queued lists together, and completes all descriptors back to the free list.
- Suspend/resume save and restore global and per-channel registers.

## Dependencies
- PCI subsystem, shared IRQs, DMA pool allocator, DMAEngine core, and platform-independent MMIO helpers.
- `linux/pch_dma.h` for the client-side slave configuration structure referenced through `chan->private`.
- Power-management helpers through `SIMPLE_DEV_PM_OPS`.

## Integration Points
- Registers a PCI driver with multiple Intel and ROHM/LAPIS device IDs and channel-count metadata in `driver_data`.
- Exposes `device_alloc_chan_resources`, `device_free_chan_resources`, `device_tx_status`, `device_issue_pending`, `device_prep_slave_sg`, and `device_terminate_all`.
- Requires client drivers to provide `struct pch_dma_slave` through `chan->private`, including RX/TX register addresses and transfer width.
- Uses `dma_pool_create()` for descriptor memory because hardware follows descriptor pointers directly.

## Risks
- `pd_tx_submit()` returns `0` instead of the assigned cookie pattern used by most dmaengine drivers, so cookie tracking relies on the broader descriptor path rather than the submit return value.
- Several functions assume the channel is idle at specific stages (`BUG_ON` in free-path/tasklet logic); unexpected hardware state can turn into kernel assertions.
- The error recovery path completes a bad descriptor chain after logging, but clients receive no structured error result beyond callback timing.
- Width limits are hardcoded per transfer size encoding, so mismatched slave configuration or oversized SG entries fail preparation.
- The driver depends on `chan->private` being populated correctly; there is no internal validation beyond direction/register selection.

## Test/Build Signals
- Module parameter `init_nr_desc_per_channel` controls initial descriptor preallocation and is a useful tunable for stress tests.
- Probe emits specific errors for PCI enable, BAR mapping, DMA mask, IRQ, and pool setup failures.
- Suspend/resume support exists and saves both controller and channel registers.
- Registration path is `module_pci_driver(pch_dma_driver)`, so PCI enumeration is the primary bring-up signal.

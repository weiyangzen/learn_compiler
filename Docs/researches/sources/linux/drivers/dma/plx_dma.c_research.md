# Research: sources/linux/drivers/dma/plx_dma.c

## Purpose
This file implements a PCI DMAEngine driver for a PLX/Microsemi switch DMA engine. It only exposes memcpy, using a large coherent ring of hardware descriptors that the device consumes asynchronously while the driver tracks head/tail progress and completion results.

## Important APIs and Data Structures
- `struct plx_dma_hw_std_desc`: hardware ring descriptor format containing packed size/flags and split source/destination addresses.
- `struct plx_dma_desc`: software descriptor with `dma_async_tx_descriptor`, pointer to its slot in the hardware ring, and original transfer size.
- `struct plx_dma_dev`: controller state containing the registered `dma_device`, one DMA channel, BAR mapping, tasklet, ring lock, head/tail indices, ring-active flag, coherent hardware ring, and parallel array of software descriptors.
- `plx_dma_prep_memcpy()`: reserves one ring slot under lock, fills addresses and size, and returns with the ring lock intentionally held.
- `plx_dma_tx_submit()`: assigns a cookie, sets the hardware valid bit after a write barrier, and releases the lock acquired during prep.
- `plx_dma_process_desc()`: consumes completed ring entries by watching the hardware clear the valid bit and interpreting write-back status/result fields.
- `plx_dma_abort_desc()`: forces remaining descriptors to complete with `DMA_TRANS_ABORTED`.
- `plx_dma_alloc_chan_resources()`: allocates the coherent hardware ring, creates software descriptor wrappers, and programs the ring registers.
- `plx_dma_issue_pending()`: writes the START control value so hardware notices newly valid descriptors.
- `plx_dma_isr()`: schedules descriptor processing when descriptor-done interrupts arrive.

## Control Flow
- PCI probe enables the device, negotiates a 48-bit then 32-bit DMA mask, maps BAR0, allocates one IRQ vector, makes the device a bus master, and calls `plx_dma_create()`.
- `plx_dma_create()` allocates controller state, requests the IRQ, initializes the ring lock and tasklet, stores the BAR pointer and PCI device under RCU, initializes one DMA channel, fills dmaengine method pointers, registers the async device, and stores driver data.
- Channel resource allocation zeroes head/tail, allocates a coherent ring of `PLX_DMA_RING_COUNT` hardware descriptors, allocates a parallel software descriptor object for each slot, and then programs the ring base/count/prefetch registers into hardware before marking the ring active.
- Memcpy preparation requires `ring_active`, available circular-buffer space, and a transfer length within `PLX_DESC_SIZE_MASK`. It reserves the next slot, fills source/destination fields and original size, optionally sets interrupt-on-done, and returns the async descriptor without releasing the ring lock.
- `tx_submit()` assigns the cookie, issues a write barrier, sets the hardware valid bit, and unlocks the ring.
- `issue_pending()` issues another barrier and writes `PLX_REG_CTRL_START_VAL` to start or continue engine processing.
- IRQ handling reads interrupt status, schedules the tasklet only for descriptor-done when the ring is active, and acknowledges all reported status bits.
- The tasklet drains completed descriptors by checking for cleared valid bits, computes residue from the hardware-reported remaining size, translates result bits into `dmaengine_result`, completes cookies, unmaps descriptors, and invokes callbacks.
- Freeing channel resources stops the ring, synchronizes IRQs, kills the tasklet, aborts any remaining descriptors, frees software descriptor wrappers, and frees the coherent hardware ring.
- Remove frees the IRQ, clears the RCU PCI pointer, stops the engine, aborts outstanding descriptors, unregisters the dmaengine device, and frees PCI IRQ vectors.

## Dependencies
- PCI subsystem, coherent DMA mapping, DMAEngine core, circular-buffer helpers, RCU, tasklets, and MMIO accessors.
- One MSI/MSI-X/legacy IRQ vector obtained through `pci_alloc_irq_vectors()`.

## Integration Points
- Registers a single-channel `DMA_MEMCPY` `dma_device`.
- Uses `device_release` to drop the held `struct device` reference and free controller memory when the dmaengine device is finally released.
- Completion callbacks receive structured `dmaengine_result` values including success, read failure, write failure, and aborted.
- The driver’s lifetime management mixes PCI probe/remove with dmaengine channel allocation/free.

## Risks
- `plx_dma_prep_memcpy()` intentionally returns with `ring_lock` held and depends on `tx_submit()` to release it; callers or future maintainers must preserve that contract.
- If `plx_dma_prep_memcpy()` succeeds but submit is never called, the lock stays held and the reserved ring slot is stranded.
- There is no scatter-gather or multi-channel support, so throughput and concurrency depend entirely on one global ring.
- The remove path can race with in-flight work, so it uses RCU pointer clearing, IRQ synchronization, and forced abort completion; mistakes here would surface as use-after-free bugs.
- Descriptor completion relies on hardware write-back clearing the valid bit in coherent memory; incorrect cacheability or device behavior would stall the ring.

## Test/Build Signals
- Probe logs `PLX DMA Channel Registered` on success.
- Channel resource allocation returns `PLX_DMA_RING_COUNT`, which reflects the fixed ring capacity exposed to clients.
- The PCI ID table matches PLX vendor `0x87D0` classed as `PCI_CLASS_SYSTEM_OTHER`.
- Module registration is through `module_pci_driver(plx_dma_pci_driver)`.

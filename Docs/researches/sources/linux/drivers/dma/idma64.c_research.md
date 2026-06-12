# Research: sources/linux/drivers/dma/idma64.c

## Purpose
This file implements the Intel integrated 64-bit DMA (`iDMA64`) core driver as a platform DMAEngine provider. It handles linked-list descriptor construction, channel start/stop/pause semantics, shared interrupt processing, coherent descriptor-pool management, and suspend/resume re-enable logic.

## Important APIs/data structures
- Top-level helpers: `idma64_off`, `idma64_on`, `idma64_probe`, `idma64_remove`, `idma64_platform_probe`, `idma64_platform_remove`.
- Per-channel helpers: `idma64_chan_init`, `idma64_chan_start`, `idma64_chan_stop`, `idma64_chan_deactivate`, `idma64_chan_activate`.
- Descriptor lifecycle: `idma64_alloc_desc`, `idma64_desc_free`, `idma64_vdesc_free`, `idma64_hw_desc_fill`, `idma64_desc_fill`.
- DMAEngine methods: `idma64_prep_slave_sg`, `idma64_issue_pending`, `idma64_tx_status`, `idma64_slave_config`, `idma64_pause`, `idma64_resume`, `idma64_terminate_all`, `idma64_synchronize`, `idma64_alloc_chan_resources`, `idma64_free_chan_resources`.
- IRQ path: `idma64_irq`, `idma64_chan_irq`.
- State objects from [idma64.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idma64.h): `struct idma64`, `struct idma64_chan`, `struct idma64_desc`, `struct idma64_hw_desc`, `struct idma64_chip`.

## Control flow
- `idma64_platform_probe()` allocates a transport wrapper, fetches the IRQ and MMIO resource, coerces the parent device to a 64-bit DMA mask, then calls `idma64_probe()`.
- `idma64_probe()` allocates `struct idma64`, turns the controller off, requests a shared IRQ, initializes two `virt_dma` channels, fills DMAEngine capabilities and callbacks, sets max segment size, and registers the DMAEngine provider.
- Submission path: `idma64_prep_slave_sg()` allocates a software descriptor, allocates one coherent linked-list item (`struct idma64_lli`) per SG entry from a DMA pool, records SG DMA addresses/lengths, and calls `idma64_desc_fill()` to chain LLP pointers and mark the final block interrupt. `idma64_issue_pending()` starts hardware when the queue is non-empty and no descriptor is active.
- Hardware execution path: `idma64_start_transfer()` dequeues the next virt-dma descriptor, reinitializes the channel context, programs `SAR/DAR/CTL/LLP`, and enables the channel.
- Completion path: shared `idma64_irq()` first rejects powered-off or spurious interrupts, reads raw transfer/error bitmaps, and calls `idma64_chan_irq()` per channel. Channel handling clears interrupt bits, marks errors or completion, completes cookies, updates byte counters, starts the next transfer, and stops the channel if no descriptor remains or an error occurred.
- Control path: pause suspends the channel without draining; terminate drains FIFO, stops hardware, frees active and queued descriptors, and returns them through virt-dma helpers. PM suspend powers off the controller; PM resume powers it back on.

## Dependencies
- Linux DMAEngine, `virt-dma`, platform driver core, DMA pool API, and MMIO helpers.
- Public chip wrapper `<linux/dma/idma64.h>`.
- Internal register and state definitions from [idma64.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idma64.h).

## Integration points
- Registers as a private DMAEngine slave provider with `DMA_DEV_TO_MEM` and `DMA_MEM_TO_DEV`.
- Uses the parent device (`sysdev`) as the DMAEngine `dev`, which ties DMA mask/coherency to the physical DMA master rather than the child platform device.
- Exposed as a `platform_driver` under `LPSS_IDMA64_DRIVER_NAME`.

## Risks
- The implementation currently hard-codes `IDMA64_NR_CHAN = 2`, so larger hardware variants are unsupported in this file.
- Residue calculation infers progress from LLP and `CTL_HI` block count, which is correct only if hardware state is coherent when sampled.
- Shared IRQ filtering depends on `STATUS_INT == 0xffffffff` meaning “controller powered off”; that is platform-specific behavior.
- `convert_burst()` compresses burst sizes to bit positions using `__fls`, so non-power-of-two or unexpected burst values may be rounded down.

## Test/build signals
- Module registration is via `module_platform_driver(idma64_platform_driver)`.
- Runtime success requires shared IRQ registration, DMA pool creation on channel allocation, `dma_async_device_register()` success, and the `"Found Intel integrated DMA 64-bit"` probe log.
- PM support is compiled through `idma64_dev_pm_ops`; suspend/resume builds are an additional signal.

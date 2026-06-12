# Research: sources/linux/drivers/dma/ppc4xx/adma.c

## Purpose
`adma.c` implements the PPC440SPe asynchronous DMA engine driver for three hardware engines: DMA0, DMA1, and the XOR accelerator. It exposes `dmaengine` operations for memcpy, XOR, RAID-6 P/Q generation, and zero-sum validation, while also handling low-level descriptor programming, interrupt processing, and platform-device lifecycle.

## Important APIs and Data Structures
- `struct ppc440spe_adma_device`: per-engine device wrapper with mapped DMA/XOR/I2O register windows, coherent descriptor pool, IRQs, and embedded `struct dma_device`.
- `struct ppc440spe_adma_chan`: per-channel software queue state, slot pools, tasklet cleanup, helper pages for P/Q validation, and embedded `struct dma_chan`.
- `struct ppc440spe_adma_desc_slot`: software descriptor wrapper around `struct dma_cdb` or `struct xor_cb`, plus async_tx metadata, slot grouping, link state, RXOR bookkeeping, and result pointers.
- `ppc440spe_adma_prep_dma_memcpy()`, `ppc440spe_adma_prep_dma_xor()`, `ppc440spe_adma_prep_dma_pq()`, `ppc440spe_adma_prep_dma_pqzero_sum()`, `ppc440spe_adma_prep_dma_xor_zero_sum()`: build hardware-ready descriptor groups for exported dmaengine operations.
- `ppc440spe_adma_tx_submit()`: assigns cookies, splices grouped slots into the channel chain, patches hardware links, and increments pending-operation accounting.
- `ppc440spe_adma_eot_handler()` / `ppc440spe_adma_err_handler()`: IRQ entry points that acknowledge device state and defer completion cleanup to a tasklet.
- `ppc440spe_async_tx_find_best_channel()`: exported policy helper that selects among registered ADMA channels based on capability, source layout, and idleness.

## Control Flow
- Module init starts in `ppc440spe_adma_init()`, which calls `ppc440spe_configure_raid_devices()` to reset shared I2O/DMA infrastructure, allocate FIFO backing memory, map MQ DCRs, and seed RAID-6 state before registering the platform driver and sysfs attributes.
- Probe in `ppc440spe_adma_probe()` identifies whether the node is DMA0, DMA1, or XOR, allocates the coherent descriptor pool, maps registers, configures the hardware block, allocates one software channel, installs IRQs, initializes capability-specific callbacks, and registers the dmaengine device.
- Runtime submission follows the usual pattern: a prep routine allocates free slots, initializes descriptor contents, records buffer lengths and flags, and returns a `dma_async_tx_descriptor`; later `ppc440spe_adma_tx_submit()` chains the group into `chan->chain`.
- `ppc440spe_adma_check_threshold()` and `ppc440spe_adma_issue_pending()` flush pending work to hardware through `ppc440spe_chan_append()`, which either pushes DMA CDB addresses into engine FIFOs or extends/refetches XOR linked lists.
- Completion handling is split: IRQ handlers call `ppc440spe_adma_device_clear_eot_status()` to drain FIFO/XOR status, then schedule `ppc440spe_adma_tasklet()`, which runs `__ppc440spe_adma_slot_cleanup()` to detect fully completed grouped transactions, invoke callbacks, unmap buffers, run dependency chains, and recycle slots.
- Removal unregisters the dmaengine device, tears down IRQs/tasklets, unmaps helper pages and coherent memory, and releases platform resources.

## Dependencies
- Linux dmaengine/async_tx core via `dma_async_device_register()`, `dma_cookie_*()`, `dma_descriptor_unmap()`, `dma_run_dependencies()`, and callback helpers.
- Device tree and platform infrastructure via OF matching, `platform_driver_register()`, `of_address_to_resource()`, `irq_of_parse_and_map()`, and `of_iomap()`.
- PPC-specific DCR accessors for MQ and I2O setup (`dcr_map()`, `dcr_write()`, `mtdcri()`), which makes this driver highly architecture-specific.
- Hardware descriptor layouts and register definitions from local headers `adma.h`, `dma.h`, and `xor.h`.
- Shared Linux primitives: spinlocks, tasklets, coherent DMA allocation, pages, completions, and sysfs driver attributes.

## Integration Points
- Registers one dmaengine channel per probed hardware engine and advertises different capability masks for DMA0/1 versus XOR.
- Exports `ppc440spe_async_tx_find_best_channel()` so RAID/async_tx users can choose the most suitable engine for XOR or PQ work.
- Exposes driver-level sysfs files `devices`, `enable`, and `poly`; `enable` triggers an internal RAID-6 self-test path, and `poly` controls MQ polynomial configuration on supported silicon.
- Consumes OF nodes compatible with `"ibm,dma-440spe"` and `"amcc,xor-accelerator"`, and also relies on separate `"ibm,i2o-440spe"` and `"ibm,mq-440spe"` nodes during shared initialization.

## Risks
- The file contains many `BUG()` / `BUG_ON()` assertions around descriptor topology, RXOR shape assumptions, and current-descriptor tracking; malformed state likely crashes the kernel instead of failing gracefully.
- Global mutable state (`ppc440spe_rxor_state`, `do_xor_refetch`, `chan_last_sub`, `xor_last_submit`, shared MQ settings) couples channels and limits concurrency, especially for RXOR.
- Hardware-specific descriptor composition is complex, especially mixed RXOR/WXOR RAID-6 paths, making regressions likely if address-order or multiplier logic changes.
- Cleanup depends on accurately inferring hardware progress from current-descriptor pointers and acknowledged status fields; mismatches can leak descriptors or complete them too early.
- Error handling is uneven: some failures degrade to log messages, while others hard-stop with BUGs; runtime fault recovery is limited.

## Test and Build Signals
- Built as a platform driver with `arch_initcall(ppc440spe_adma_init)` and `module_exit(ppc440spe_adma_exit)`.
- Self-test signal exists in `ppc440spe_test_raid6()`, which is invoked through the `enable` sysfs attribute to verify RAID-6 activation by running a WXOR transaction and checking for an all-zero result page.
- Probe-time success/failure is tracked in `ppc440spe_adma_devices[]` and surfaced through the `devices` sysfs attribute.
- No standalone unit tests or KUnit hooks appear in this file; validation is hardware- and boot-path-driven.

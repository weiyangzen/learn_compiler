# Research: sources/linux/drivers/crypto/hisilicon/sec/sec_drv.c

## Purpose
`sec_drv.c` is the legacy HiSilicon SEC platform driver and queue engine. It initializes SEC hardware blocks, allocates and configures per-queue DMA rings, handles queue interrupts and completion ordering, manages a global pool of devices/queues, and registers the SEC crypto algorithms at probe time.

## Important APIs/Data Structures
- `struct sec_dev_info`: per-device container holding mapped register regions, queue array, DMA pool, and device-global locks/state.
- `struct sec_queue`: per-hardware-queue state including command/completion/debug rings, MMIO base, expected completion ordering, software queue support, and shadow context pointers.
- `sec_queue_send()`, `sec_queue_can_enqueue()`, `sec_queue_empty()`: exported queue operations used by `sec_algs.c`.
- `sec_queue_alloc_start_safe()` and `sec_queue_stop_release()`: exported queue lifecycle helpers that choose a least-busy device and return/release a running queue.
- `sec_probe()` / `sec_remove()`: platform driver entry points.
- `sec_isr_handle()` / `sec_isr_handle_th()`: threaded interrupt pair that retire out-of-order completions in logical order.

## Control Flow
- Probe begins in `sec_probe()`: set a 64-bit DMA mask, allocate `sec_dev_info`, create a DMA pool for hardware SGLs, initialize clocks/reset/common hardware state via `sec_base_init()`, then configure all 16 hardware queues and their IRQs.
- Queue configuration runs through `sec_queue_config()`: set queue identity, allocate coherent DMA pages for command/CQ/debug rings, map per-queue MMIO resources, and program queue registers in `sec_queue_hw_init()`.
- Once all queues are ready, `sec_algs_register()` exposes the algorithm layer, `platform_set_drvdata()` stores the device pointer, and `sec_id_alloc()` publishes the device into the global least-busy pool used by request contexts.
- Consumers call `sec_queue_alloc_start_safe()`, which chooses the least-loaded `sec_dev_info`, allocates the first idle queue under `dev_lock`, and starts it with interrupts enabled.
- Requests submitted through `sec_queue_send()` are copied into the command ring, tracked in `shadow[]`, and made visible to hardware by advancing the write pointer.
- Interrupt handling reads the out-of-order completion ring, marks completed queue IDs in `unprocessed`, and only invokes the registered callback in-order starting from `queue->expected`, preserving request sequencing for upper layers.
- Removal reverses the process: withdraw the device from the global ID list, unregister crypto algorithms, tear down queue IRQs/resources, and disable the hardware block.

## Dependencies
- Linux platform driver, DMA-coherent allocation, IRQ/threaded IRQ APIs, IOMMU domain inspection, and standard kernel synchronization primitives.
- `sec_drv.h` for descriptor, queue, and request structure definitions.
- `sec_algs.c` for algorithm registration and the shared callback entry point installed into each command ring.

## Integration Points
- Serves as the hardware backend for `sec_algs.c`; that file does not program hardware directly and instead depends on the queue APIs exported here.
- Registers as a platform driver for OF compatibles `hisilicon,hip06-sec` / `hisilicon,hip07-sec` and ACPI ID `HISI02C1`.
- Publishes a simple cross-device load-balancing scheme through `sec_devices[]` and `sec_queue_alloc_start_safe()`.

## Risks
- Queue completion ordering is reconstructed in software using the out-of-order ring plus a bitmap; corruption of `expected` or `unprocessed` state would stall the queue.
- All sixteen queues are configured eagerly at probe time, so partial failures trigger multi-stage unwind logic that is easy to break during maintenance.
- The least-busy queue allocator ignores NUMA and CPU locality by design, which the comments call out as a throughput limitation for future work.
- `sec_queue_aw_pkgattr()` ignores its `aw_pkg` argument and always sets the package bit, which may be intentional but is a potential semantic footgun.

## Test/Build Signals
- Probe-time registration of `sec_algs_register()` shows the driver is only considered functional once both queue hardware and crypto algorithms come up.
- The platform-driver tables and `module_platform_driver(sec_driver)` macro are the main build/runtime signals for device binding.
- Interrupt-driven completion, DMA pool creation, and IOMMU-sensitive cache/stream-ID setup indicate meaningful testing should include both translated and untranslated DMA environments.

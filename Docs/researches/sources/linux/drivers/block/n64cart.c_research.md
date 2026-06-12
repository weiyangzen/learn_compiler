# Research: sources/linux/drivers/block/n64cart.c

## Purpose
`n64cart.c` implements a minimal read-only block driver for Nintendo 64 cartridge storage exposed through the PI DMA engine. It turns a memory-mapped platform device plus module parameters (`start`, `size`) into a simple `gendisk`.

## Important APIs/data structures
- PI register helpers: `n64cart_write_reg()`, `n64cart_read_reg()`, and `n64cart_wait_dma()` abstract the memory-mapped DMA engine.
- `n64cart_do_bvec()` is the core transfer helper. It DMA-maps one bio segment, programs the PI registers, waits for completion, and unmaps the buffer.
- `n64cart_submit_bio()` is the block entry point. It iterates over all bio segments and invokes `n64cart_do_bvec()`.
- `static const struct block_device_operations n64cart_fops` exposes only `.submit_bio`.
- `n64cart_probe()` allocates and registers the read-only `gendisk`.
- `static struct platform_driver n64cart_driver` and `n64cart_init()` provide platform-driver integration.

## Control flow
- Module initialization calls `platform_driver_probe()` with `n64cart_probe()`.
- Probe validates the `start` and `size` module parameters, requiring a nonzero address/size and 4 KiB size alignment.
- Probe maps the platform MMIO resource with `devm_platform_ioremap_resource()`, allocates a disk with fixed 4 KiB logical/physical block sizes, marks it read-only and no-partitions, sets capacity from `size`, and calls `add_disk()`.
- Reads arrive through `n64cart_submit_bio()`. The driver derives a byte position from `bi_sector`, walks each `bio_vec`, and issues one DMA read per segment.
- `n64cart_do_bvec()` enforces 8-byte alignment expectations, maps the buffer for `DMA_FROM_DEVICE`, waits for PI idle, programs DRAM/cart/write registers, waits again, and completes the bio or errors it.

## Dependencies
- Platform device and MMIO helpers from the Linux device model.
- Block layer disk allocation and bio iteration helpers.
- DMA mapping API, specifically `dma_map_bvec()` and `dma_unmap_page()`.
- N64-specific PI register semantics encoded in local constants rather than a shared hardware header.

## Integration points
- Integrates with the platform bus under driver name `n64cart`.
- Exposes a block disk named `n64cart`.
- Uses `disk->private_data` to carry the parent `struct device *` into the DMA submission path.
- Depends on module parameters supplied by the boot/runtime environment to define the readable window.

## Risks
- The driver only supports reads; there is no write path and no partition support.
- `reg_base` is global rather than per-device, which is acceptable only if the environment truly has a single relevant instance.
- Busy-wait loops in `n64cart_wait_dma()` have no timeout, so a wedged PI engine could stall indefinitely.
- Alignment requirements are enforced only with `WARN_ON_ONCE()`, not hard failure before DMA programming.
- The code assumes the cart region and DMA engine semantics match the constants exactly; there is little defensive checking beyond parameter validation.

## Test/build signals
- Build signal is the successful module initialization via `module_init(n64cart_init)`.
- Runtime signals include probe-time errors for missing parameters or non-4 KiB size alignment, plus a log line reporting the exported disk size in KiB.
- IO success is observed through normal bio completion; failures go through `bio_io_error()`.
- There are no dedicated tests in the file, so validation is mainly platform bring-up and successful read access.

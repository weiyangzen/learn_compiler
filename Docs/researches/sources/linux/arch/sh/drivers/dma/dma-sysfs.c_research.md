# Research: sources/linux/arch/sh/drivers/dma/dma-sysfs.c

## Purpose
DMA-engine implementation file at `sources/linux/arch/sh/drivers/dma/dma-sysfs.c`. It binds specific SH DMA hardware or bridge logic to the common DMA API.

## Important APIs/Data Structures
- Functions or entry points: `dma_show_devices`, `dma_subsys_init`, `dma_show_dev_id`, `dma_store_dev_id`, `dma_store_config`, `dma_show_mode`, `dma_store_mode`, `dma_create_sysfs_files`, ....
- Data structures: `bus_type`.
- Key macros or constants: `dma_ro_attr(field, fmt)`.

## Control Flow
Initialization is anchored by initcall hooks such as `dma_subsys_init`. Within the file, the main callable steps revolve around `dma_show_devices`, `dma_subsys_init`, `dma_show_dev_id`, `dma_store_dev_id`, `dma_store_config`, `dma_show_mode`, ..., with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/kernel.h>`, `<linux/init.h>`, `<linux/stat.h>`, `<linux/device.h>`, `<linux/platform_device.h>`, `<linux/err.h>`, `<linux/string.h>`, `<asm/dma.h>`.
- Observed subsystem dependencies: `DMA subsystem types`, `platform-device registration`.

## Integration Points
- Sits between SH board code or platform setup and the DMA clients that request channels through the architecture DMA API.
- Call-level integration is visible through symbols such as `dma_show_devices`, `dma_subsys_init`, `dma_show_dev_id`, `dma_store_dev_id`, `dma_store_config`, ....

## Risks
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.

## Test/Build Signals
- Initcall presence (`dma_subsys_init`) means boot logs and successful subsystem registration are the first runtime checks.

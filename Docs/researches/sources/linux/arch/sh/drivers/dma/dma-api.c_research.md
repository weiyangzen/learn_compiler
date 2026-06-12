# Research: sources/linux/arch/sh/drivers/dma/dma-api.c

## Purpose
Architecture-level DMA management layer for SuperH. It exposes the common channel registration, allocation, transfer, and procfs reporting interfaces used by SH DMA engines.

## Important APIs/Data Structures
- Functions or entry points: `list_for_each_entry`, `get_nr_channels`, `get_dma_residue`, `request_dma`, `free_dma`, `dma_wait_for_completion`, `dma_configure_channel`, `dma_xfer`, ....
- Exported symbols: `get_dma_info`, `get_dma_channel`, `get_dma_residue`, `request_dma`, `free_dma`, `dma_wait_for_completion`, `dma_configure_channel`, `dma_xfer`, ....
- Data structures: `dma_channel`.

## Control Flow
Initialization is anchored by initcall hooks such as `dma_api_init`. Within the file, the main callable steps revolve around `list_for_each_entry`, `get_nr_channels`, `get_dma_residue`, `request_dma`, `free_dma`, `dma_wait_for_completion`, ..., with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/module.h>`, `<linux/spinlock.h>`, `<linux/proc_fs.h>`, `<linux/seq_file.h>`, `<linux/list.h>`, `<linux/platform_device.h>`, `<linux/mm.h>`, ....
- Observed subsystem dependencies: `DMA subsystem types`, `platform-device registration`.

## Integration Points
- Sits between SH board code or platform setup and the DMA clients that request channels through the architecture DMA API.
- Call-level integration is visible through symbols such as `get_dma_info`, `get_dma_channel`, `get_dma_residue`, `request_dma`, `free_dma`, ....

## Risks
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.

## Test/Build Signals
- Initcall presence (`dma_api_init`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
- Exported symbols imply link-time consumers across the architecture; unresolved-symbol or modpost failures are immediate integration signals.

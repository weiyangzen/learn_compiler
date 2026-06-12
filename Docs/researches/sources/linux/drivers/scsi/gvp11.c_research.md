# Research: sources/linux/drivers/scsi/gvp11.c

## Purpose
This file implements the GVP Series II Amiga Zorro SCSI driver, bridging GVP DMA registers to the shared WD33C93 SCSI controller core.

## Important APIs/Data Structures
`struct gvp11_hostdata` embeds `WD33C93_hostdata`, the mapped `gvp11_scsiregs`, and the device pointer. `gvp11_intr()` handles shared Amiga port interrupts. `dma_setup()` maps command buffers, allocates bounce buffers when DMA address constraints fail, programs DMA direction/address/bank, and starts DMA. `dma_stop()` stops DMA and unmaps or copies bounce-buffer data. `check_wd33c93()` probes indirect WD33C93 register behavior. `gvp11_probe()` and `gvp11_remove()` implement Zorro lifecycle.

## Control Flow
Probe validates DMA mask and board size, reserves the register region, checks for a WD33C93 chip, allocates a SCSI host, initializes secret GVP registers and WD33C93 callbacks, requests `IRQ_AMIGA_PORTS`, enables DMA interrupts, adds/scans the host, and stores driver data. DMA setup maps the current SCSI pointer and falls back from direct DMA to kmalloc bounce to Amiga chip RAM if address masks reject the mapping.

## Dependencies
The file depends on Amiga/Zorro platform APIs, Amiga chip memory allocation, Linux DMA mapping, SCSI midlayer APIs, and local `wd33c93.h`/`gvp11.h`.

## Integration Points
The `gvp11_scsi_template` connects WD33C93 queue, abort, reset, and proc handlers to the SCSI core. Zorro device IDs select default DMA masks for supported GVP boards.

## Risks
Bounce-buffer paths are complex and address-mask driven; incorrect unmap/free decisions can leak memory or corrupt data. Probe uses direct volatile register pokes and assumes 64KB board size distinguishes SCSI boards from RAM boards. Busy-waiting on DMA controller state can hang if hardware is broken.

## Test/Build Signals
Build coverage requires Amiga/Zorro and WD33C93 support. Runtime signals include WD33C93 probe success, IRQ handling only when `GVP11_DMAC_INT_PENDING` is set, successful DMA mapping or bounce allocation, and discovered SCSI devices after scan.

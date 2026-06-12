# Research: sources/linux/drivers/scsi/mac_scsi.c

## Purpose
`mac_scsi.c` is the generic Macintosh NCR5380 SCSI front-end. It adapts the common `NCR5380.c` core to classic Mac register spacing, module/boot parameters, pseudo-DMA transfer routines, IIfx control-register behavior, and platform-device probing.

## Important APIs/Data Structures
The file defines NCR5380 integration macros before including `NCR5380.h` and `NCR5380.c`. These macros supply implementation fields (`pdma_residual`), register accessors using 16-byte register spacing, pseudo-DMA callbacks, interrupt/queue/reset function names, and info/abort handlers.

Module parameters configure queue depth, commands per LUN, SG table size, pseudo-DMA threshold, host ID, and Toshiba delay. Non-module boot parsing accepts `mac5380=` options.

The pseudo-DMA layer consists of m68k assembly macros `MOVE_BYTE`, `MOVE_WORD`, and `MOVE_16_WORDS`, plus `mac_pdma_recv()` and `mac_pdma_send()` wrappers that handle bus-error recovery and uncertain residuals. NCR5380 DMA callbacks are `macscsi_pread()`, `macscsi_pwrite()`, `macscsi_dma_xfer_len()`, and `macscsi_dma_residual()`.

`mac_scsi_template` binds the generated NCR5380 queue, abort, reset, and info functions to the SCSI mid-layer.

## Control Flow
Probe obtains platform memory resources for PIO and optional PDMA, verifies a controller register with `hwreg_present()`, applies module/boot parameter overrides, forces one SG entry on IIfx, allocates a SCSI host and private NCR5380 data, chooses pseudo-DMA if a PDMA resource exists and `setup_use_pdma` is nonzero, then calls `NCR5380_init()` with late DMA setup. It optionally registers a shared IRQ, resets the bus if needed, adds the host, stores driver data, and scans.

The common NCR5380 core calls `macscsi_dma_xfer_len()` to decide if pseudo-DMA is worth using: it returns zero when pseudo-DMA is disabled or the residual is below the threshold. `macscsi_pread()` and `macscsi_pwrite()` loop while DRQ is available, transfer chunks up to 512 bytes, toggle IIfx handshake mode around each chunk, update `pdma_residual`, and set DID_ERROR if a bus error leaves the command state uncertain. `macscsi_wait_for_drq()` checks phase match, IRQ, DRQ, and uses polite polling before timeout.

Removal unregisters the SCSI host, frees IRQ, exits the NCR5380 core, and releases the host. The driver uses `module_platform_driver_probe()`, so runtime unbind is not expected and the remove path is marked exit-only.

## Dependencies
This file depends on m68k Macintosh platform data, raw I/O accessors, hardware probing, Mac IRQ/resource setup, SCSI host APIs, and the generic NCR5380 core source/header included directly.

## Integration Points
It integrates the platform driver named `"mac_scsi"` with the SCSI mid-layer through `mac_scsi_template`. The common NCR5380 implementation supplies most protocol/error handling, while this file supplies machine-specific register access, pseudo-DMA, and probe/remove plumbing.

## Risks
The pseudo-DMA assembly uses exception-table fixups and encodes subtle assumptions about bus-error timing. Send-side bus errors can leave uncertain target ACK state, causing command retry/error handling to matter. The IIfx special case changes SG table sizing and control-register state. Because `NCR5380.c` is included directly, macro definitions must be correct before inclusion or the generated functions will bind to wrong operations.

## Test/Build Signals
Build requires the m68k Mac platform and NCR5380 core. Runtime signals include successful hardware presence detection, parameter overrides reflected in the host template, correct IRQ or polling operation, pseudo-DMA only above the configured threshold, stable IIfx transfers, clean bus reset, and no residual mismatches after read/write transfers.

# Research: sources/linux/drivers/scsi/zorro7xx.c

## Purpose
Implements an Amiga Zorro SCSI driver for NCR53C710-based controllers such as PowerUP, WarpEngine, A4091, and GForce boards. It adapts board-specific Zorro address offsets to the generic NCR_700 SCSI core.

## Important APIs/Data Structures
Uses `struct scsi_host_template zorro7xx_scsi_driver_template`, local `struct zorro_driver_data`, the `zorro7xx_zorro_tbl` device table, and Zorro driver callbacks `zorro7xx_init_one` and `zorro7xx_remove_one`.

## Control Flow
Probe computes the controller address from either an absolute offset or the Zorro resource base, reserves the Zorro device, allocates NCR_700 host parameters, maps or translates the IO address, configures clock/chip options, calls `NCR_700_detect`, requests the shared Amiga ports IRQ, stores host driver data, and scans the host. Remove unregisters the SCSI host, releases NCR_700 resources, unmaps high addresses, frees host parameters, releases IRQ, and releases the Zorro device.

## Dependencies
Depends on Amiga Zorro bus APIs, Amiga interrupt constants, Zorro II address translation with `ZTWO_VADDR`, optional `ioremap` for high addresses, SCSI midlayer, and the `53c700.h` NCR_700 core.

## Integration Points
Registers a `zorro_driver` named `zorro7xx-scsi` with multiple board product ids. Integrates with the SCSI midlayer through `NCR_700_detect`, `scsi_scan_host`, `scsi_remove_host`, and `NCR_700_release`.

## Risks
Board-specific offsets and absolute address handling are brittle hardware knowledge. The global template name is rewritten per probe, which is simple but shared across devices. IRQ sharing on `IRQ_AMIGA_PORTS` depends on correct NCR interrupt filtering. Cleanup order must keep host private data valid until after `NCR_700_release`.

## Test/Build Signals
Build requires Amiga Zorro, m68k Amiga hardware definitions, SCSI, and NCR_700 support. Runtime signals include successful Zorro reservation, controller detection, shared IRQ request, SCSI scan, interrupt-driven command completion, and removal with the correct address unmapping branch.

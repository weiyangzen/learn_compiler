# Research: sources/linux/drivers/scsi/bvme6000_scsi.c

## Purpose

`bvme6000_scsi.c` is a platform driver for BVME6000 systems with an NCR53C710 SCSI controller. It adapts board-specific register, IRQ, and chip-parameter details to the shared `53c700` SCSI core and registers a synthetic platform device during module initialization.

## Important APIs and Data Structures

- `bvme6000_scsi_driver_template` is the `struct scsi_host_template` passed to `NCR_700_detect()`. It sets the host name, proc name, host SCSI ID, and module owner.
- `struct NCR_700_Host_Parameters` is allocated as host private data and filled with BVME6000 hardware-specific settings: MMIO base, controller clock, 710-chip flag, and extra mode/control/test bits.
- `bvme6000_scsi_device` stores the platform device registered by module init.
- The platform driver provides `bvme6000_probe()` and `bvme6000_device_remove()`.

## Control Flow

Module initialization registers the platform driver, then creates a platform device named `"bvme6000-scsi"`. Probe first checks `MACH_IS_BVME6000` and returns `-ENODEV` if loaded on any other machine. On matching hardware it allocates `NCR_700_Host_Parameters`, fills the board-specific values, calls `NCR_700_detect()` to create/register the SCSI host, records base address, host ID, and IRQ, requests `BVME_IRQ_SCSI` with `NCR_700_intr`, stores the host in platform driver data, and calls `scsi_scan_host()`.

Remove obtains the host from platform data, removes the SCSI host from the midlayer, releases the shared NCR 700 resources, frees the hostdata allocation, and releases the IRQ. Module exit unregisters the synthetic platform device and platform driver.

## Dependencies

- Architecture-specific BVME6000 definitions from `<asm/bvme6000hw.h>` provide `MACH_IS_BVME6000`, `BVME_NCR53C710_BASE`, and `BVME_IRQ_SCSI`.
- The shared NCR 53c700 driver provides `NCR_700_detect()`, `NCR_700_intr()`, `NCR_700_release()`, `struct NCR_700_Host_Parameters`, and chip-control constants.
- SCSI core provides `Scsi_Host`, scanning, removal, and host reference APIs.
- Platform bus infrastructure provides driver/device registration and per-device driver data.

## Integration Points

- This file is the board glue between the generic `53c700` core and BVME6000 hardware.
- SCSI devices behind the controller become visible only after `scsi_scan_host()` completes in probe.
- The interrupt path is delegated entirely to `NCR_700_intr`, with this file responsible for wiring the board IRQ to the host pointer.

## Risks

- `hostdata->clock = 40` is noted as dependent on CPU clock; incorrect timing could break controller operation on variants.
- Probe error unwinding must keep `hostdata`, SCSI host references, and IRQ registration balanced.
- Remove frees `hostdata` before `free_irq(host->irq, host)` in the current sequence after `NCR_700_release()`. Changes need to preserve assumptions about what `NCR_700_release()` owns and whether interrupt handlers can still run.
- The driver creates its own platform device, so duplicate platform-device registration elsewhere would conflict.

## Test and Build Signals

- Build requires the relevant m68k/BVME6000 architecture headers and the `53c700` driver support.
- Runtime success is signaled by probe returning zero, IRQ registration success, `scsi_scan_host()` discovering attached devices, and module unload removing the host without leaked IRQs or host references.
- Negative tests include loading on non-BVME6000 hardware, failing `NCR_700_detect()`, and failing `request_irq()`.

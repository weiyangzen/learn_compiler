# Research: sources/linux/drivers/scsi/mvme16x_scsi.c

## Purpose
Implements the MVME16x NCR53C710 SCSI controller driver using the generic NCR 53c700 core and a synthetic platform device.

## Important APIs/Data Structures
Key objects are `mvme16x_scsi_driver_template`, `mvme16x_scsi_driver`, and `mvme16x_scsi_device`. Main functions are `mvme16x_probe`, `mvme16x_device_remove`, `mvme16x_scsi_init`, and `mvme16x_scsi_exit`. Hardware/core state is passed through `struct NCR_700_Host_Parameters` and `struct Scsi_Host`.

## Control Flow
Module init registers a platform driver and then registers a simple platform device named `mvme16x-scsi`. Probe rejects non-MVME16x systems or boards configured without a SCSI chip, allocates host parameters, fills fixed MMIO base, clock, and 710-specific settings, detects the controller through `NCR_700_detect`, requests the SCSI IRQ, enables PCCchip2 SCSI interrupts, stores host driver data, and scans. Removal disables PCCchip2 interrupts, removes the host, releases the NCR core host, frees hostdata, and frees the IRQ.

## Dependencies
Depends on m68k MVME16x hardware definitions, platform device APIs, SCSI/SPI transport headers, and the generic `53c700.h` core.

## Integration Points
The driver registers as a platform driver despite fixed board hardware, allowing normal driver probe/remove flow. SCSI queueing and interrupt handling are delegated to the NCR 53c700 core through `NCR_700_detect`, `NCR_700_intr`, and `NCR_700_release`.

## Risks
The driver uses fixed MMIO addresses and interrupt-controller registers, so incorrect machine detection or board configuration is hazardous. The hardcoded 50 MHz clock is marked as CPU-clock dependent. Error paths return `-ENODEV` for most probe skips/failures, which can blur expected absence and real setup failures.

## Test/Build Signals
Build requires MVME16x architecture headers and the NCR 53c700 core. Runtime signals include platform device creation, host detection, IRQ request success, visible SCSI host scan, correct interrupt enable/disable around probe/remove, and clean failure when `MVME16x_CONFIG_NO_SCSICHIP` is set.

# Research: sources/linux/drivers/scsi/zalon.c

## Purpose
Provides a PA-RISC GSC driver for Bluefish/Zalon 720 SCSI hardware using the NCR53c8xx core. It performs Zalon module setup, interrupt routing, NCR chip attachment, and SCSI host scanning.

## Important APIs/Data Structures
Uses `struct ncr_chip zalon720_chip`, `struct scsi_host_template zalon7xx_template`, `struct ncr_device`, and a `struct parisc_driver`. Key functions are `zalon_probe`, `zalon_remove`, `zalon7xx_init`, and `zalon7xx_exit`.

## Control Flow
Module init first initializes the NCR53c8xx core, then registers a PA-RISC driver. Probe maps the device HPA, resets the IO module, enables interrupt/prefetch/packing flags, allocates a GSC IRQ, programs EIM routing, prepares NCR register bits, fills `struct ncr_device`, calls `ncr_attach`, requests the IRQ, adds the SCSI host, and scans it. Remove reverses host registration, NCR release, and IRQ allocation.

## Dependencies
Depends on PA-RISC device discovery, GSC IRQ allocation, raw MMIO access, NCR53c8xx core APIs, Linux SCSI host registration, and shared IRQ handling.

## Integration Points
Matches PA-RISC device id `{ HPHW_A_DMA, ..., 0x00089 }`. Integrates with the NCR53c8xx driver through `ncr53c8xx_init`, `ncr_attach`, `ncr53c8xx_intr`, `ncr53c8xx_release`, and `ncr53c8xx_exit`.

## Risks
The probe path maps HPA registers before many failure points and relies on NCR release for most cleanup; missing unmap semantics should be reviewed with the NCR/GSC ownership model. Hardware setup uses raw writes and busy-waits for reset-ready state. The disabled `lasi_scsi_clock` code documents an old PDC ambiguity and is intentionally compiled out.

## Test/Build Signals
Build coverage requires PA-RISC, GSC, SCSI, and NCR53c8xx support. Runtime signals are Zalon version logging, successful IRQ allocation, `ncr_attach` success, `scsi_add_host` success, device scan, interrupt delivery through `ncr53c8xx_intr`, and clean module unload.

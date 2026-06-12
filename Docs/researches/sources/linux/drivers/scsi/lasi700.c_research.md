# Research: sources/linux/drivers/scsi/lasi700.c

## Purpose
Implements the PA-RISC LASI SCSI driver for 53c700/53c710-compatible controllers.

## Important APIs/Data Structures
Defines PA-RISC device IDs for LASI 700 and LASI 710, a `scsi_host_template` named `"LASI SCSI 53c700"`, and the `parisc_driver` with `lasi700_probe` and `lasi700_driver_remove`. Controller settings live in `struct NCR_700_Host_Parameters`.

## Control Flow
Probe derives the SCSI core base from the device HPA plus `LASI_SCSI_CORE_OFFSET`, allocates host parameters, sets a 32-bit DMA mask, maps controller registers, selects clock and chip quirks based on `sversion`, calls `NCR_700_detect`, installs the shared IRQ, stores the host pointer, and scans the SCSI host. Remove reverses the sequence by removing the host, releasing NCR_700 state, freeing IRQ, unmapping registers, and freeing host parameters.

## Dependencies
Depends on PA-RISC device matching and HPA resources, SCSI host and SPI transport headers, Linux DMA APIs, register mapping, IRQ APIs, and the shared `53c700` core driver.

## Integration Points
Registers as a PA-RISC bus driver named `"lasi_scsi"`. The shared NCR 53c700 core provides detection, interrupt handling, and host release, while the SCSI midlayer performs scanning and device management.

## Risks
Probe cleanup must account for partially initialized hostdata and mapped registers. LASI 700 and 710 differ in clock, endian forcing, chip710 mode, burst length, and DMA mode flags; incorrect `sversion` handling would destabilize transfers. The remove function is marked exit-only, consistent with this older platform-driver style.

## Test/Build Signals
Build for PA-RISC with the 53c700 core. Validate matching both LASI versions, register mapping, IRQ request failure cleanup, SCSI scan, interrupt handling through `NCR_700_intr`, and clean module/driver unload where supported.

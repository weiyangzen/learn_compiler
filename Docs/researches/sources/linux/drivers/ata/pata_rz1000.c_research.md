# Research: sources/linux/drivers/ata/pata_rz1000.c
## Purpose
This file exists to make RZ1000 and RZ1001 ATA controllers safe by disabling the chipset's broken readahead behavior. Once that fix is applied, the driver presents the hardware to libata as a very conservative PIO-only controller.

## Important APIs/Data Structures
The critical routines are `rz1000_set_mode()`, `rz1000_fifo_disable()`, `rz1000_init_one()`, and `rz1000_reinit_one()` for resume. `rz1000_set_mode()` intentionally forces every enabled device to PIO0-like software state regardless of what the hardware might otherwise advertise.

## Control Flow
Probe prints the version, calls `rz1000_fifo_disable()` to clear the dangerous read-ahead bit in PCI config register `0x40`, and only then hands the device to `ata_pci_sff_init_one()`. On suspend/resume builds, resume first restores generic PCI state, reapplies the readahead-disable fix, and then resumes the libata host.

## Dependencies
The file depends on PCI config-space access and libata SFF helpers. Its functional contract is dominated less by transfer setup than by the requirement that the safety fix always succeed before any ATA traffic is allowed.

## Integration Points
The driver claims the PCTECH RZ1000/RZ1001 PCI IDs and otherwise plugs into libata as a normal PIO-only PCI ATA host. The custom resume path is its main integration point with power management because the readahead-disable bit must survive suspend transitions.

## Risks
The comments are explicit that using the hardware without disabling readahead risks data corruption, so this is a safety-first driver rather than a performance-oriented one. The resume path even panics if the supposedly impossible re-disable failure occurs, which underlines that the driver treats continued operation after that point as unsafe.

## Test/Build Signals
The clear runtime signal is the log line stating that chipset readahead was disabled. If that message is absent or probe fails with the matching error, the driver intentionally refuses to expose the controller to libata.

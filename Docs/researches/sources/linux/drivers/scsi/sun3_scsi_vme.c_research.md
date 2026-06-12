# Research: sources/linux/drivers/scsi/sun3_scsi_vme.c

## Purpose
`sun3_scsi_vme.c` is a tiny compile-time wrapper that builds the Sun3 NCR5380 driver in VME-board mode. It defines `SUN3_SCSI_VME` and then includes `sun3_scsi.c`, causing that shared implementation to select VME-specific register probing, DMA programming, names, aliases, and cleanup paths.

## Important APIs/Data Structures
This file declares no functions or structures directly. Its important API is the `SUN3_SCSI_VME` preprocessor symbol, which changes the definitions inside the included `sun3_scsi.c`. In that included implementation, the affected data structures are `struct sun3_dma_regs`, the `sun3_scsi_template`, and global DMA state; the affected functions include VME resource probing in `sun3_scsi_probe`, VME DMA setup/start/finish, and VME interrupt-vector setup.

## Control Flow
Compilation of this file is equivalent to compiling `sun3_scsi.c` after setting `SUN3_SCSI_VME`. The resulting module uses `DRV_MODULE_NAME` `sun3_scsi_vme`, platform alias `platform:sun3_scsi_vme`, and SCSI host name `Sun3 NCR5380 VME SCSI`. Probe loops through possible VME resources, maps each as VME16 space, tests DMA CSR accessibility, and uses VME-specific DVMA mapping and FIFO/count register handling.

## Dependencies
The wrapper depends completely on `sun3_scsi.c`, which must be safe to include as a translation unit. Its VME behavior also depends on the Sun3 VME MMIO and DVMA helpers referenced by the conditional code in that file.

## Integration Points
The file provides the separate VME build artifact/driver identity while avoiding source duplication. It integrates with platform device matching through the alias and driver name produced by the included implementation. The SCSI midlayer integration remains the NCR5380 host template from `sun3_scsi.c`.

## Risks
Because this is an include-based variant, any unguarded global symbol or static initialization in `sun3_scsi.c` affects both onboard and VME builds. The wrapper itself has no runtime checks; correctness depends on all `#ifdef SUN3_SCSI_VME` regions in the included file staying coherent. It also inherits the single-controller global-state limitation noted in the shared implementation.

## Test/Build Signals
The primary build signal is that this translation unit compiles without duplicate symbol or section mismatch issues and emits the VME-named platform driver. Runtime validation requires a `sun3_scsi_vme` platform device with VME resources, successful VME CSR probe, IRQ request, SCSI host registration, and working DMA transfers through the VME-specific path.

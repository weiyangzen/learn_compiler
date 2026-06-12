# Research: sources/linux/drivers/scsi/mvme147.c

## Purpose
Implements the built-in MVME147 SCSI host adapter driver around the WD33C93 core. It handles board detection, IRQ registration, simple PCC DMA setup, and SCSI host registration/scanning for MVME147 systems.

## Important APIs/Data Structures
The driver defines `mvme147_intr`, `dma_setup`, `dma_stop`, `mvme147_host_template`, `mvme147_init`, and `mvme147_exit`. It uses `struct Scsi_Host`, `struct WD33C93_hostdata`, `wd33c93_regs`, and SCSI queueing/error callbacks supplied by the WD33C93 core. Constants `CAN_QUEUE` and `CMD_PER_LUN` come from the companion header.

## Control Flow
Module init exits quietly on non-MVME147 machines. On matching hardware it allocates a SCSI host, assigns fixed MMIO base and IRQ numbers, initializes WD33C93 register addresses and hostdata, calls `wd33c93_init`, requests SCSI and DMA IRQs, enables PCC SCSI/DMA interrupts, adds the SCSI host, and scans. Interrupts dispatch SCSI-port IRQs to `wd33c93_intr` and acknowledge DMA IRQs through the PCC. Exit removes the host, frees both IRQs, and releases the host.

## Dependencies
Depends on m68k MVME147 hardware definitions, `wd33c93.h`, SCSI midlayer headers, bus address conversion, and cache maintenance helpers `cache_clear`/`cache_push`.

## Integration Points
Integrated as a legacy board-specific SCSI host driver through `module_init`/`module_exit`. The SCSI midlayer sees WD33C93 callbacks, while DMA setup/stop callbacks are supplied to the WD33C93 core.

## Risks
The driver uses fixed physical addresses and board registers, so it is only valid on MVME147 hardware. DMA uses `virt_to_bus` and explicit cache maintenance, which are architecture-sensitive. Error cleanup after failing the second IRQ only frees the SCSI-port IRQ. The bus-reset block is disabled because it caused boot problems.

## Test/Build Signals
Build requires the MVME147 architecture headers and WD33C93 core. Runtime signals are successful host registration on `MACH_IS_MVME147`, IRQ handling for both SCSI and DMA interrupts, DMA transfer correctness with cache coherency, and clean unload after `scsi_remove_host`.

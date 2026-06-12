# Research: sources/linux/arch/mips/include/asm/sgi/wd.h

## Purpose
This header provides platform data for the SGI WD93 SCSI driver.

## Important APIs/Data Structures
It defines `struct sgiwd93_platform_data`, containing a controller `unit`, IRQ number, pointer to `struct hpc3_scsiregs`, and raw `wdregs` pointer for the external WD93 register block.

## Control Flow
There is no logic in the header itself. Board code constructs this platform-data record and passes it to the WD93 driver, which then uses the HPC3 DMA/control registers and the external WD93 registers together.

## Dependencies
The header depends on `asm/sgi/hpc3.h` for the SCSI register-block type.

## Integration Points
This is the SGI-specific glue between platform discovery and the generic-ish WD93 SCSI driver. It packages the exact DMA/control window and external register pointer that the driver needs.

## Risks
The main risk is mismatching `unit`, `irq`, or MMIO pointers to the actual hardware instance. Since the structure contains raw addresses, there is no safety layer in this header.

## Test/Build Signals
Build signals are limited to successful compilation of platform and driver code around the structure. Runtime signals would include successful probe, interrupt handling, and DMA-backed SCSI transfers on SGI hardware.

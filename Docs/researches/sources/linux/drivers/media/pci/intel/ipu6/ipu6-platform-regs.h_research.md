# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-platform-regs.h

## Purpose
This header defines IPU6 subsystem register offsets outside the buttress and CSI-specific headers. It covers unified address-space assumptions, ISYS/PSYS IOMMU offsets, SPC/DMEM offsets, ISYS and PSYS IRQ registers, SRAM/CDC configuration, remapping flags, and DMA access-block register definitions.

## Important APIs/Data Structures
Key macros include IPU6 unified base offset, ISYS/PSYS IOMMU offsets, MMU stream-ID register offsets, ISYS/PSYS SPC and DMEM offsets, ISYS unispart IRQ registers and bits, CDC threshold registers, secure-mode package directory offset, SPC status/control bits, S2M/CSI no-remap flags, DMA top AB group offsets, AB target/access enums, and PSYS GPDEV firmware IRQ definitions.

## Control Flow
The PCI driver uses these constants to create hardware variant platform data and configure SPC firmware boot state. ISYS runtime setup uses IRQ and CDC threshold registers. The MMU implementation uses MMU stream-ID offsets. Firmware stream pin configuration uses the no-remapping constants.

## Dependencies
The header depends only on `linux/bits.h`.

## Integration Points
It is included by `ipu6.c`, `ipu6-isys.c`, `ipu6-isys-video.c`, and `ipu6-mmu.c`. It ties static platform data to the register programming performed during probe, runtime resume, and firmware stream setup.

## Risks
These offsets encode a uniform address map shared by several IPU6 generations. Incorrect offsets in platform data can break MMU programming, firmware boot, interrupt delivery, or pixel remapping. The comments note hardware-specific behavior such as secure-mode package directory placement.

## Test/Build Signals
Build signals include successful compilation of IPU6 PCI, ISYS, video, and MMU code. Runtime signals include MMU hardware init, firmware SPC configuration, ISYS interrupt setup, and correct unmodified pixel ordering when no-remapping flags are used.

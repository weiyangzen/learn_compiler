# Research: sources/linux/arch/mips/include/asm/sgi/hpc3.h

## Purpose
This header defines the SGI HPC3 peripheral controller register layout, including PBUS DMA channels, SCSI DMA, SEEQ Ethernet DMA, interrupt status, EEPROM, RTC, and direct peripheral register windows.

## Important APIs/Data Structures
Key structures are `hpc_dma_desc`, `hpc3_pbus_dmacregs`, `hpc3_scsiregs`, `hpc3_ethregs`, and `hpc3_regs`. Important symbols include descriptor flags like `HPCDMA_EOX` and `HPCDMA_OWN`, per-channel control bits such as `HPC3_PDMACTRL_ACT`, SCSI and Ethernet control masks, the chip base addresses `HPC3_CHIP0_BASE` and `HPC3_CHIP1_BASE`, and the globals `hpc3c0`, `hpc3c1`, and `sgihpc_init()`.

## Control Flow
DMA operation is descriptor-driven. Software builds linked `hpc_dma_desc` chains, points channel descriptor registers at them, and starts transfers by programming the appropriate control registers. Interrupt status is then harvested from `istat0` and `istat1`, with the header warning that the two-register split is required because of a hardware bug. Direct PIO access to external device windows is available through the tail of `struct hpc3_regs`.

## Dependencies
Dependencies include `linux/types.h` and `asm/page.h`. The register structures assume 32-bit MMIO accesses and direct-mapped physical base usage elsewhere in platform code.

## Integration Points
SGI SCSI, Ethernet, PBUS peripheral, EEPROM, RTC, and DMA-support drivers all depend on this file. Smaller platform-data headers like `seeq.h` and `wd.h` refer back to these register structures.

## Risks
This header carries several hardware-specific pitfalls: mixed semantic read/write control registers, a documented interrupt-status hardware quirk, and a large sparse MMIO layout where wrong offsets can easily hit unrelated devices. DMA ownership and end-of-chain flags must also be interpreted correctly.

## Test/Build Signals
Build signals include successful type use by SGI peripheral drivers. Runtime signals would include working SCSI and Ethernet DMA, correct IRQ decoding from both status registers, and functional access to EEPROM/RTC/peripheral control windows.

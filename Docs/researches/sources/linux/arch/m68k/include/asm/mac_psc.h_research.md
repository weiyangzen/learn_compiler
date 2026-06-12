# Research: sources/linux/arch/m68k/include/asm/mac_psc.h

## Purpose
Defines the Apple Peripheral System Controller interface used on AV Macs for interrupt banks and multiple DMA engines, including partially reverse-engineered sound and one-shot DMA blocks.

## Important APIs/Data Structures
- Publishes PSC base offsets for IFR/IER banks, one-shot DMA control/address/length/command registers, and free-running sound DMA registers.
- Exports raw accessor helpers `psc_write_byte/word/long()` and `psc_read_byte/word/long()`, plus interrupt hooks `psc_register_interrupts()`, `psc_irq_enable()`, and `psc_irq_disable()`.
- Uses the global `psc` MMIO pointer as the backing register base.

## Control Flow
- Platform code maps `psc`, then higher-level drivers compute block-specific offsets and use the accessor helpers to control DMA or acknowledge interrupts.
- Interrupts are organized as four banked IFR/IER groups associated with different levels.

## Dependencies
- Depends on Macintosh AV hardware probing and mapping.

## Integration Points
- Used by Mac68k AV subsystems for Ethernet, SCSI, floppy, SCC, and sound DMA handling.
- Its interrupt hooks integrate the PSC into the broader Mac IRQ hierarchy defined in `macints.h`.

## Risks
- The header explicitly documents reverse-engineered and uncertain registers, especially for sound and FDC DMA, so semantics may be incomplete.
- Raw untyped access helpers put responsibility for width and ordering on every caller.

## Test/Build Signals
- Build signal is successful compilation of AV Mac support against the PSC APIs.
- Runtime validation includes DMA channel operation, interrupt banking, and safe sound-DMA shutdown during boot.

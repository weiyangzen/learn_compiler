# Research: sources/linux/arch/arm/mach-rpc/floppydma.S

## Purpose
Contains the tiny FIQ handlers used by the RPC floppy pseudo-DMA path.

## Important APIs/Data Structures
- `floppy_fiqin_start`/`floppy_fiqin_end` implement device-to-memory byte transfer.
- `floppy_fiqout_start`/`floppy_fiqout_end` implement memory-to-device byte transfer.
- Register conventions are imposed by `dma.c`: `r9` residue count, `r10` buffer pointer, `r11` floppy register base.

## Control Flow
Each handler decrements the remaining byte count and performs one byte transfer on every FIQ. The input path reads from the floppy register and stores to RAM; the output path loads from RAM or zero-fills once exhausted, then writes to the device.

## Dependencies
Depends on the FIQ setup in `dma.c`, which loads these handlers and pre-populates their working registers.

## Integration Points
Used exclusively by the `floppy_enable_dma()` path in `dma.c`.

## Risks
These handlers assume exact register setup and hardware register spacing. Any mismatch causes corrupted floppy transfers or runaway FIQs.

## Test/Build Signals
Validated only through working floppy DMA/FIQ transfers on actual hardware.

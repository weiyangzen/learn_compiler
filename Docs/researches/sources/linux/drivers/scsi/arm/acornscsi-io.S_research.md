# Research: sources/linux/drivers/scsi/arm/acornscsi-io.S

## Purpose
This ARM assembly file provides optimized PIO-style block transfer routines for the Acorn SCSI card. It copies data between the card's memory-mapped I/O area and system memory in compact 16-, 8-, 4-, and 2-byte chunks.

## Important APIs/Data Structures
- `ENTRY(__acornscsi_in)` exports `void __acornscsi_in(unsigned int addr_start, char *buffer, int length)`, transferring data from the SCSI card address to memory.
- `ENTRY(__acornscsi_out)` exports `void __acornscsi_out(unsigned int addr_start, char *buffer, int length)`, transferring data from memory to the SCSI card address.
- `LOADREGS` abstracts return-register restore syntax for `__APCS_32__` versus `__APCS_26__`.
- The code uses ARM registers directly: `r0` is the I/O address, `r1` is the memory buffer, `r2` is length, and callee-saved registers are pushed/popped around the transfer loops.

## Control Flow
Both routines align the I/O start address down to a 4-byte boundary with `bic r0, r0, #3`. The input routine builds a 16-bit mask in `lr`, then repeatedly reads groups of words from the I/O address, packs useful low-halfword data into full memory words, and stores them to the destination buffer. It falls through from a 16-byte loop to 8-, 4-, and 2-byte tail handlers.

The output routine mirrors that pattern. It loads full words from memory, splits/duplicates halfword lanes into the format expected by the card's I/O area, writes groups of words, and then handles 8-, 4-, and 2-byte tails. Conditional `LOADREGS(eqfd, ...)` returns early when the requested length is exactly exhausted at a tail boundary.

## Dependencies
The file depends on ARM assembler conventions from `<linux/linkage.h>` and `<asm/assembler.h>`, plus Acorn hardware definitions from `<mach/hardware.h>`. It is ARM-specific and supports both APCS-32 and APCS-26 return conventions through preprocessor conditionals.

## Integration Points
- The sibling Makefile links this file as `acornscsi-io.o` into the composite `acornscsi_mod.o` object for `CONFIG_SCSI_ACORNSCSI_3`.
- The C Acorn SCSI driver is expected to call the exported `__acornscsi_in` and `__acornscsi_out` entry points for data movement.
- The routines assume the Acorn SCSI card presents data in a layout where useful bytes/halfwords can be extracted or expanded through these ARM word operations.

## Risks
- The comment before `__acornscsi_out` names the input prototype, but the code implements output; callers must rely on the symbol and actual implementation, not that duplicated comment.
- Alignment and length assumptions are low-level. Odd or unexpected lengths depend on the 2-byte tail path and conditional byte store behavior.
- Register save/restore correctness depends on the APCS mode. A wrong `__APCS_*__` definition would affect returns.
- This code is not portable beyond the ARM/Acorn environment and is tightly coupled to the card's I/O data layout.

## Test/Build Signals
- Build `CONFIG_SCSI_ACORNSCSI_3` for an Acorn ARM target to assemble `acornscsi-io.S` and link `acornscsi_mod.o`.
- Verify exported symbols resolve from the C Acorn SCSI driver.
- Hardware or emulator tests should transfer lengths that hit 16-byte loops and 8-, 4-, and 2-byte tails in both directions, including unaligned starting I/O addresses.

# Research: sources/linux/arch/sparc/include/asm/io-unit.h

## Purpose
Defines the sun4d IO-UNIT DVMA translation model, its PTE bit layout, and the software bookkeeping structure used to allocate DVMA space.

## Important APIs/Data Structures
- Address-space macros: `IOUNIT_DMA_BASE`, `IOUNIT_DMA_SIZE`, `IOUNIT_DVMA_SIZE`, and bitmap range partition macros.
- IOPTE bit definitions such as `IOUPTE_PAGE`, `IOUPTE_CACHE`, `IOUPTE_STREAM`, `IOUPTE_WRITE`, and `IOUPTE_VALID`.
- `struct iounit_struct` stores the DVMA bitmap, lock, page-table pointer, rotor allocation hints, and limits.

## Control Flow
Drivers or platform DMA code allocate DVMA ranges by manipulating the bitmap and then install IO-UNIT page-table entries using the bit definitions here. The rotor/limit fields suggest round-robin allocation heuristics across differently sized bitmap regions.

## Dependencies
- Includes spinlock support, page-table types, and `asm/page.h`.
- Relies on `iopte_t` from SPARC page definitions.

## Integration Points
Used by sun4d SBUS DMA support, where CPU MMU mappings and IO-UNIT DVMA mappings are distinct and must be coordinated by platform DMA code.

## Risks
Wrong PTE bits or bitmap math would cause DMA to target wrong physical pages. The comments also call out incomplete streaming-cache understanding, so hardware-specific cache behavior is a known maintenance risk.

## Test/Build Signals
Build signal is successful inclusion by sun4d DMA code. Runtime signals are stable SBUS DMA, correct 64 MB DVMA window management, and absence of DMA alias/corruption bugs.

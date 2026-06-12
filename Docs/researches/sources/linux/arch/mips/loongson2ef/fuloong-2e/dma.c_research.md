# Research: sources/linux/arch/mips/loongson2ef/fuloong-2e/dma.c

## Purpose
- Defines the simple Fuloong 2E physical-to-DMA address translation rule.

## Important APIs/Data Structures
- `phys_to_dma()` ORs bit 31 so DMA addresses land in the expected PCI window.
- `dma_to_phys()` clears that same top bit when translating device DMA addresses back to physical memory.

## Control Flow
- Both helpers are pure bit transforms with no board probing or conditional behavior.

## Dependencies
- Uses the generic direct-DMA API contract and assumes the board PCI/DMA window is fixed at `0x80000000`.

## Integration Points
- Complements the PCI window setup in common Loongson 2EF PCI code so software and hardware agree on DMA addressing.

## Risks
- The mapping is only valid for this board layout; using it on a different aperture would corrupt DMA transactions.

## Test/Build Signals
- Runtime signals are functional DMA-capable devices and the absence of buffer-address aliasing or I/O faults.

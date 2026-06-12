# Research: sources/linux/arch/mips/loongson2ef/fuloong-2e/Makefile

## Purpose
- Defines the Fuloong 2E board-specific object list for the Loongson 2EF build.

## Important APIs/Data Structures
- Kbuild variable `obj-y` includes `irq.o`, `reset.o`, and `dma.o` for unconditional board support.

## Control Flow
- Kbuild links these objects whenever the Fuloong 2E board directory is selected by the parent architecture build.

## Dependencies
- Depends on the surrounding Loongson 2EF Kbuild logic to descend into this directory.

## Integration Points
- Controls which board overrides augment the common 2EF code path for IRQ routing, reset, and DMA mapping.

## Risks
- A missing object here would silently drop essential board behavior at link time.

## Test/Build Signals
- Build validation is that the three objects compile and appear in the final board image; runtime validation comes from IRQ, DMA, and reboot working on Fuloong 2E.

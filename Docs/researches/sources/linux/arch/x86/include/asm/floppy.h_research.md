# Research: sources/linux/arch/x86/include/asm/floppy.h

## Purpose
Provides x86-specific floppy-driver DMA and pseudo-DMA support, including IRQ glue, ISA-DMA constraints, and virtual-DMA fallbacks for transfers that cannot use the legacy DMA engine directly.

## Important APIs/Data Structures
- Exported or inline routines: `floppy_interrupt`, `__get_dma_pages`
- Important macros/constants: `_ASM_X86_FLOPPY_H`, `_CROSS_64KB`, `SW`, `CSW`, `fd_request_dma`, `fd_free_dma`, `fd_enable_irq`, `fd_disable_irq`, `fd_free_irq`, `fd_get_dma_residue`, `fd_dma_mem_alloc`, `fd_dma_setup` (plus 9 more in the file)

## Control Flow
Request-time logic chooses hard DMA versus virtual DMA based on addressability, 64 KiB crossing, and high-memory/vmalloc placement; IRQ handling drains programmed transfers until controller status changes, then hands completion back to the generic floppy interrupt path.

## Dependencies
- Direct includes: `<linux/sizes.h>`, `<linux/vmalloc.h>`.
- Build signal from the file itself: approximately 296 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Included by the floppy driver to bind generic floppy logic to ISA DMA APIs, `request_irq()`, `inb/outb`, `vmalloc`, and legacy platform constants such as `FLOPPY_DMA` and `FLOPPY_IRQ`.

## Risks
The code mixes real DMA and programmed-DMA fallback with hardware timing delays. Bugs here show up as silent data corruption, hanging transfers, or IRQ storms on very old hardware.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.

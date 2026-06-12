# Research: sources/linux/arch/x86/include/asm/dma.h

## Purpose
Collects the legacy ISA DMA controller register map, addressing limits, and request/free helpers used by old-style x86 DMA consumers.

## Important APIs/Data Structures
Key callable interfaces: `request_dma`, `free_dma`. Notable macros/constants: `_ASM_X86_DMA_H`, `dma_outb`, `dma_outb`, `dma_inb`, `MAX_DMA_CHANNELS`, `MAX_DMA_PFN`, `MAX_DMA32_PFN`, `MAX_DMA_ADDRESS`, `MAX_DMA_ADDRESS`, `IO_DMA1_BASE`, `IO_DMA2_BASE`, `DMA1_CMD_REG`.

## Control Flow
The header is mostly register definitions and I/O helper macros, with small API hooks for channel ownership management.

## Dependencies
Direct dependencies are `linux/spinlock.h`, `asm/io.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs DMA controller or DMA mapping support includes this header and then calls or expands the exported names directly.

## Risks
Legacy DMA programming is fragile because of page/segment limits, channel scarcity, and direct hardware register programming.

## Test/Build Signals
Relevant signals are compile-time coupling to 2 include(s), 2 declared or inline API surface(s), 58 macro/constant definition(s), header size of about 311 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.

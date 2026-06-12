# Research: sources/linux/arch/sparc/include/asm/ebus_dma.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: ifndef __ASM_SPARC_EBUS_DMA_H.

## Important APIs And Data Structures
Externally declared helpers or entry points include `ebus_dma_register()`, `ebus_dma_irq_enable()`, `ebus_dma_unregister()`, `ebus_dma_request()`, `ebus_dma_prepare()`, `ebus_dma_residue()`, `ebus_dma_addr()`, `ebus_dma_enable()`. Named data structures exposed or defined here include `struct ebus_dma_info`. Important macros/constants include `__ASM_SPARC_EBUS_DMA_H`, `EBUS_DMA_FLAG_USE_EBDMA_HANDLER`, `EBUS_DMA_FLAG_TCI_DISABLE`, `EBUS_DMA_EVENT_ERROR`, `EBUS_DMA_EVENT_DMA`, `EBUS_DMA_EVENT_DEVICE`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites.

## Dependencies
Dependencies are implicit in the surrounding architecture subtree and the symbols imported through includes.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.

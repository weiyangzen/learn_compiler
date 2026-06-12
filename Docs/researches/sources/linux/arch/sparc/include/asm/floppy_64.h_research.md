# Research: sources/linux/arch/sparc/include/asm/floppy_64.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: floppy.h: Sparc specific parts of the Floppy driver..

## Important APIs And Data Structures
Primary callable symbols include `sun_82077_fd_inb()`, `sun_82077_fd_outb()`, `sun_fd_disable_dma()`, `sun_fd_set_dma_mode()`, `sun_fd_set_dma_addr()`, `sun_fd_set_dma_count()`, `sun_fd_enable_dma()`, `sparc_floppy_irq()`, plus 24 more symbols. Externally declared helpers or entry points include `char()`, `int()`, `sbus_readb()`, `floppy_interrupt()`, `inb()`, `ebus_dma_residue()`, `ebus_dma_irq_enable()`, `udelay()`, plus 1 more declarations. Named data structures exposed or defined here include `struct sun_flpy_controller`, `struct sun_floppy_ops`, `struct sun_pci_dma_op`, `struct device_node`, `struct platform_device`. Important macros/constants include `__ASM_SPARC64_FLOPPY_H`, `drs_82077`, `dcr_82077`, `fd_inb`, `fd_outb`, `fd_enable_dma`, `fd_disable_dma`, `fd_request_dma`, plus 20 more macros.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header.

## Dependencies
Direct include dependencies: `linux/of.h`, `linux/of_platform.h`, `linux/dma-mapping.h`, `linux/string.h`, `asm/auxio.h`, `asm/ebus_dma.h`, `asm/ns87303.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.

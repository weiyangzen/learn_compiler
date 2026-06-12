# Research: sources/linux/arch/sparc/include/asm/floppy_32.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: asm/floppy.h: Sparc specific parts of the Floppy driver..

## Important APIs And Data Structures
Primary callable symbols include `sun_set_dor()`, `sun_read_dir()`, `sun_82072_fd_inb()`, `sun_82072_fd_outb()`, `sun_82077_fd_inb()`, `sun_82077_fd_outb()`, `virtual_dma_init()`, `sun_fd_disable_dma()`, plus 7 more symbols. Externally declared helpers or entry points include `char()`, `sun_read_dir()`, `sparc_floppy_request_irq()`, `DEFINE_SPINLOCK()`. Named data structures exposed or defined here include `struct sun_flpy_controller`, `struct sun_floppy_ops`, `struct platform_device`, `struct device_node`, `struct resource`. Important macros/constants include `__ASM_SPARC_FLOPPY_H`, `release_region`, `request_region`, `dcr_82072`, `status1_82077`, `status2_82077`, `drs_82077`, `dcr_82077`, plus 26 more macros.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header.

## Dependencies
Direct include dependencies: `linux/of.h`, `linux/of_platform.h`, `linux/pgtable.h`, `asm/idprom.h`, `asm/oplib.h`, `asm/auxio.h`, `asm/setup.h`, `asm/page.h`, `asm/irq.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.

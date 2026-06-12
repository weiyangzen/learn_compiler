# Research: sources/linux/arch/sparc/include/asm/device.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: Arch specific extensions to struct device.

## Important APIs And Data Structures
Externally declared helpers or entry points include `of_propagate_archdata()`. Named data structures exposed or defined here include `struct device_node`, `struct platform_device`, `struct dev_archdata`, `struct pdev_archdata`, `struct resource`. Important macros/constants include `_ASM_SPARC_DEVICE_H`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites.

## Dependencies
Direct include dependencies: `asm/openprom.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.

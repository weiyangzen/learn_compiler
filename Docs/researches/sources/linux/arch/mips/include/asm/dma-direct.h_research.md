# Research: sources/linux/arch/mips/include/asm/dma-direct.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Key structs include `struct device`. Exported entry points include `phys_to_dma()`, `dma_to_phys()`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `phys_to_dma()`, `dma_to_phys()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types.

## Integration Points
DMA subsystem code and bus-specific drivers depend on these mappings and helper contracts.

## Risks
The main risk is contract drift between this header and the code that assumes its constants or layouts.

## Test/Build Signals
The header is 8 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.

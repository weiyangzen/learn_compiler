# Research: sources/linux/include/asm-generic/dma.h

## Purpose
Defines generic DMA addressability defaults and ISA DMA compatibility constants.

## Important APIs/Data Structures
- Macros and aliases: `MAX_DMA_ADDRESS`.
- Data declarations: 2 extern declaration(s).

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: None visible in this header.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Driver probe tests, sparse address-space checking, and boot tests on platforms using generic I/O accessors are the practical signals.

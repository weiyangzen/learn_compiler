# Research: sources/linux/arch/sh/include/cpu-sh3/cpu/dma-register.h

## Purpose
Declares DMAC register offsets and bit definitions shared by the SH DMA engine support code.

## Important APIs/Data Structures
- Key data structures or typed layouts include `enum (anonymous)`.
- Representative exported IDs or selector values include `XMIT_SZ_8BIT`, `XMIT_SZ_16BIT`, `XMIT_SZ_32BIT`, `XMIT_SZ_128BIT`.
- Important macros and constants include `CPU_DMA_REGISTER_H`, `CHCR_TS_LOW_MASK`, `CHCR_TS_LOW_SHIFT`, `CHCR_TS_HIGH_MASK`, `CHCR_TS_HIGH_SHIFT`, `DMAOR_INIT`, `TS_SHIFT`, `TS_INDEX2VAL(i)`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- Most behavior is declarative; runtime code elsewhere interprets these register offsets, bit definitions, or IDs when programming the hardware block.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- CPU-family headers in this subtree are typically consumed through higher-level `asm/` selector headers, so they depend on the active SH CPU family chosen at build time.

## Integration Points
- This CPU-specific header feeds the SH architecture selector headers, board support code, or drivers for the matching SoC family.
- The definitions here are typically consumed by architecture setup code or platform drivers that program the named hardware block.

## Risks
- Register-definition errors are difficult to validate without the exact target hardware and often fail as hangs or nonresponsive peripherals.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `CPU_DMA_REGISTER_H`, `CHCR_TS_LOW_MASK`, `CHCR_TS_LOW_SHIFT`, `CHCR_TS_HIGH_MASK`, `CHCR_TS_HIGH_SHIFT`, `DMAOR_INIT`, ... without falling back to generic definitions.
- File shape signal: this header is 38 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.

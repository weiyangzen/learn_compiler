# Research: sources/linux/arch/sh/include/cpu-sh4/cpu/dma-register.h

## Purpose
Describes CPU-family-local SH hardware state through register definitions, pin-function enumerations, ABI save areas, or helper declarations that other architecture code uses to program this processor variant.

## Important APIs/Data Structures
- Macro `#define CPU_DMA_REGISTER_H`.
- Macro `#define DMAOR_INIT	DMAOR_DME`.
- Macro `#define CHCR_TS_LOW_MASK	0x00000018`.
- Macro `#define CHCR_TS_LOW_MASK	0x00000018`.
- Macro `#define CHCR_TS_HIGH_MASK	0x00300000`.
- Contains 2 `enum` block(s), typically used for GPIO, DMA, or hardware-block identifiers.

## Control Flow
The file is declarative. Callers select enum values or macros from these tables, then feed them to pinctrl, DMA, IRQ, or low-level board setup code which performs the actual register writes elsewhere.

## Dependencies
- Other SH architecture code includes this header for register, ABI, or pin-function metadata.

## Integration Points
- Integrated by whatever SH code includes this header during build or boot.

## Risks
Large GPIO, IRQ, and register maps are easy to desynchronize from silicon manuals. A single wrong identifier can misroute interrupts, drive the wrong pin function, or gate the wrong hardware block.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.

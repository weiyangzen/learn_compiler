# Research: sources/linux/arch/sh/include/cpu-sh4a/cpu/dma.h

## Purpose
Describes CPU-family-local SH hardware state through register definitions, pin-function enumerations, ABI save areas, or helper declarations that other architecture code uses to program this processor variant.

## Important APIs/Data Structures
- Macro `#define __ASM_SH_CPU_SH4_DMA_SH7780_H`.
- Macro `#define DMTE0_IRQ	evt2irq(0x800)`.
- Macro `#define DMTE4_IRQ	evt2irq(0xb80)`.
- Macro `#define DMAE0_IRQ	evt2irq(0xbc0)	/* DMA Error IRQ*/`.
- Macro `#define SH_DMAC_BASE0	0xFE008020`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Includes <linux/sh_intc.h>
- Other SH architecture code includes this header for register, ABI, or pin-function metadata.

## Integration Points
- Integrated by whatever SH code includes this header during build or boot.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.

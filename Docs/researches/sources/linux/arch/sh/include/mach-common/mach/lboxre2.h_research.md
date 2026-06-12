# Research: sources/linux/arch/sh/include/mach-common/mach/lboxre2.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define IRQ_CF1		evt2irq(0x320)	/* CF1 */`.
- Macro `#define IRQ_CF0		evt2irq(0x340)	/* CF0 */`.
- Macro `#define IRQ_INTD	evt2irq(0x360)	/* INTD */`.
- Macro `#define IRQ_ETH1	evt2irq(0x380)	/* Ether1 */`.
- Macro `#define IRQ_ETH0	evt2irq(0x3a0)	/* Ether0 */`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Includes <linux/sh_intc.h>
- Includes <asm/io_generic.h>
- Board support files under `arch/sh/boards` consume these constants and declarations.

## Integration Points
- Integrated by whatever SH code includes this header during build or boot.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.

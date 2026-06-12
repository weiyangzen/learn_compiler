# Research: sources/linux/arch/sh/include/mach-sdk7786/mach/fpga.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define SRSTR		0x000`.
- Macro `#define  SRSTR_MAGIC	0x1971	/* Fixed magical read value */`.
- Macro `#define INTASR		0x010`.
- Macro `#define INTAMR		0x020`.
- Macro `#define MODSWR		0x030`.
- Prototype or external symbol `extern void __iomem *sdk7786_fpga_base;`.
- Prototype or external symbol `extern void sdk7786_fpga_init(void);`.
- Prototype or external symbol `extern void sdk7786_nmi_init(void);`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Includes <linux/io.h>
- Includes <linux/types.h>
- Includes <linux/bitops.h>
- Board support files under `arch/sh/boards` consume these constants and declarations.

## Integration Points
- Declares cross-file symbols that board or CPU setup code must define.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.

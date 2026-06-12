# Research: sources/linux/arch/sh/include/mach-common/mach/sh7763rdp.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define MSTPCR1 0xFFC80038`.
- Macro `#define PORT_PSEL0	0xFFEF0070`.
- Macro `#define PORT_PSEL1	0xFFEF0072`.
- Macro `#define PORT_PSEL2	0xFFEF0074`.
- Macro `#define PORT_PSEL3	0xFFEF0076`.
- Prototype or external symbol `int sh7763rdp_irq_demux(int irq);`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Includes <asm/addrspace.h>
- Includes <asm/io_generic.h>
- Board support files under `arch/sh/boards` consume these constants and declarations.

## Integration Points
- Declares cross-file symbols that board or CPU setup code must define.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.

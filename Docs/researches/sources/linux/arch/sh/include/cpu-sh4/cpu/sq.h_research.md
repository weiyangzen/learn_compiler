# Research: sources/linux/arch/sh/include/cpu-sh4/cpu/sq.h

## Purpose
Describes CPU-family-local SH hardware state through register definitions, pin-function enumerations, ABI save areas, or helper declarations that other architecture code uses to program this processor variant.

## Important APIs/Data Structures
- Macro `#define SQ_QACR0		(P4SEG_REG_BASE  + 0x38)`.
- Macro `#define SQ_QACR1		(P4SEG_REG_BASE  + 0x3c)`.
- Macro `#define SQ_ADDRMAX              (P4SEG_STORE_QUE + 0x04000000)`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Includes <asm/addrspace.h>
- Includes <asm/page.h>
- Other SH architecture code includes this header for register, ABI, or pin-function metadata.

## Integration Points
- Integrated by whatever SH code includes this header during build or boot.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.

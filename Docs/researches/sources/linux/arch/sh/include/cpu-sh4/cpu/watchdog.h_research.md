# Research: sources/linux/arch/sh/include/cpu-sh4/cpu/watchdog.h

## Purpose
Describes CPU-family-local SH hardware state through register definitions, pin-function enumerations, ABI save areas, or helper declarations that other architecture code uses to program this processor variant.

## Important APIs/Data Structures
- Macro `#define WTBST_HIGH	0x55`.
- Macro `#define WTCNT_R		0xffcc0010 /*WDTCNT*/`.
- Macro `#define WTCSR		0xffcc0004 /*WDTCSR*/`.
- Macro `#define WTCNT		0xffcc0000 /*WDTST*/`.
- Macro `#define WTST		WTCNT`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Other SH architecture code includes this header for register, ABI, or pin-function metadata.

## Integration Points
- Integrated by whatever SH code includes this header during build or boot.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.

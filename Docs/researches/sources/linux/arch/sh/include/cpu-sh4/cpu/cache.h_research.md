# Research: sources/linux/arch/sh/include/cpu-sh4/cpu/cache.h

## Purpose
Describes CPU-family-local SH hardware state through register definitions, pin-function enumerations, ABI save areas, or helper declarations that other architecture code uses to program this processor variant.

## Important APIs/Data Structures
- Macro `#define SH_CCR		0xff00001c	/* Address of Cache Control Register */`.
- Macro `#define CCR_CACHE_OCE	0x0001	/* Operand Cache Enable */`.
- Macro `#define CCR_CACHE_WT	0x0002	/* Write-Through (for P0,U0,P3) (else writeback)*/`.
- Macro `#define CCR_CACHE_CB	0x0004	/* Copy-Back (for P1) (else writethrough) */`.
- Macro `#define CCR_CACHE_OCI	0x0008	/* OC Invalidate */`.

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

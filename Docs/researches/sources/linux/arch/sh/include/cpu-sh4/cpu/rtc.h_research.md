# Research: sources/linux/arch/sh/include/cpu-sh4/cpu/rtc.h

## Purpose
Describes CPU-family-local SH hardware state through register definitions, pin-function enumerations, ABI save areas, or helper declarations that other architecture code uses to program this processor variant.

## Important APIs/Data Structures
- Macro `#define __ASM_SH_CPU_SH4_RTC_H`.
- Macro `#define RTC_BIT_INVERTED	0x40	/* bug on SH7750, SH7750S */`.
- Macro `#define RTC_DEF_CAPABILITIES	RTC_CAP_4_DIGIT_YEAR`.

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

# Research: sources/linux/arch/x86/include/asm/ist.h

## Purpose
Declares the x86 IST BIOS information object on top of the UAPI IST definitions.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_IST_H`

## Control Flow
No control flow locally beyond exposing the `ist_info` object for runtime consumers.

## Dependencies
- Direct includes: `<uapi/asm/ist.h>`.
- Build signal from the file itself: approximately 14 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by Intel SpeedStep/IST-related platform code that needs BIOS-provided IST capability data.

## Risks
Small surface and mostly data exposure; correctness depends on external producers and consumers agreeing on the UAPI struct layout.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.

# Research: sources/linux/arch/x86/include/asm/kbdleds.h

## Purpose
Provides the x86 default keyboard LED policy by deriving initial NumLock state from BIOS keyboard status.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_KBDLEDS_H`

## Control Flow
The inline helper reads `boot_params.kbd_status` and returns a default LED bitmask.

## Dependencies
- Direct includes: `<asm/setup.h>`.
- Build signal from the file itself: approximately 18 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by keyboard initialization to decide the default LED/NumLock state on x86.

## Risks
Low risk functionally; it is mainly a platform-behavior quirk for laptop keypads and BIOS conventions.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.

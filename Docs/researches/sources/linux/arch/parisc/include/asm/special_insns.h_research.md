# Research: sources/linux/arch/parisc/include/asm/special_insns.h

## Purpose
Architecture header that defines PARISC special instruction wrappers for control registers, space registers, and probing.

## Important APIs/Data Structures
Important macros/constants: `lpa`, `lpa_user`, `prober_user`, `CR_EIEM`, `CR_CR16`, `CR_EIRR`, `mfctl`, `mtctl`, `get_eiem`, `set_eiem`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.

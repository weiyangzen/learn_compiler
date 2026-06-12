# Research: sources/linux/arch/x86/include/asm/inat_types.h

## Purpose
Defines the primitive scalar types used by the x86 instruction-attribute subsystem.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_INAT_TYPES_H`

## Control Flow
No runtime logic; this header only fixes the underlying typedefs.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 15 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Included by `inat.h` and any code that needs the canonical types for instruction bytes, attribute words, or decoded values.

## Risks
Small but structural: changing widths would invalidate table encodings and decoder assumptions.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.

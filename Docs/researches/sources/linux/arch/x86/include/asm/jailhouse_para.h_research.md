# Research: sources/linux/arch/x86/include/asm/jailhouse_para.h

## Purpose
Declares the predicate that reports whether the kernel is running under Jailhouse paravirtualization.

## Important APIs/Data Structures
- Exported or inline routines: `jailhouse_paravirt`
- Important macros/constants: `_ASM_X86_JAILHOUSE_PARA_H`

## Control Flow
Callers query the boolean helper at runtime and branch accordingly.

## Dependencies
- Direct includes: `<linux/types.h>`.
- Build signal from the file itself: approximately 26 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by platform or paravirt code that needs to gate behavior on the Jailhouse environment.

## Risks
Tiny API, but a false positive or false negative affects every Jailhouse-specific branch that depends on it.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.

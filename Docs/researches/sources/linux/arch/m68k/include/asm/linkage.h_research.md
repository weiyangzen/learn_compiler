# Research: sources/linux/arch/m68k/include/asm/linkage.h

## Purpose
Defines assembler alignment directives and the m68k `asmlinkage_protect` family used to keep GCC from reusing caller-owned stack argument slots.

## Important APIs/Data Structures
- Exposes `__ALIGN`, `__ALIGN_STR`, `asmlinkage_protect()`, and arity-specific helpers `__asmlinkage_protect0` through `__asmlinkage_protect6`.

## Control Flow
- Protection macros expand to empty inline asm constraints that mark arguments as live memory inputs until function end, shaping compiler behavior rather than runtime execution.

## Dependencies
- Depends only on GCC-style inline assembly semantics.

## Integration Points
- Used by low-level entry and syscall-style code where ABI correctness matters more than optimizer freedom.

## Risks
- This header encodes compiler-workaround behavior, so portability to different compilers or optimizer versions is limited.
- If omitted at sensitive call boundaries, stack-slot corruption can appear as subtle ABI breakage.

## Test/Build Signals
- Build signal is successful compilation of low-level asmlinkage functions with the intended constraints.
- Validation is mostly indirect: stable syscall/exception behavior and absence of stack-argument clobber regressions.

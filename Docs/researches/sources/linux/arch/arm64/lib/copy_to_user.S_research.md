# Research: sources/linux/arch/arm64/lib/copy_to_user.S

## Purpose
This file implements `__arch_copy_to_user`, the ARM64 primitive for copying kernel memory into user memory with fault recovery.

## Important APIs/Data Structures
The exported API is `__arch_copy_to_user`. Like the opposite direction, it defines byte/halfword/word/pair macros and a MOPS wrapper, then reuses `copy_template.S`. The notable data flow difference is that stores, not loads, are the faulting uaccess operations.

## Control Flow
The wrapper computes the end address, remembers the original source in `srcin`, runs the shared template, and returns zero on full success. The fault labels adjust destination progress, optionally attempt a last single-byte store, and compute the count of bytes not copied.

## Dependencies
It depends on `asm-uaccess` helpers, assembler/cache macros, and the shared template in [`sources/linux/arch/arm64/lib/copy_template.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/copy_template.S). Build inclusion is controlled by [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This is the symmetric peer of [`sources/linux/arch/arm64/lib/copy_from_user.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/copy_from_user.S). Exception semantics must align with the uaccess fixup logic summarized in [`sources/linux/arch/arm64/mm/extable.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/extable.c).

## Risks
The key risks are incorrect residual counts on store faults, mismatch with shared-template register assumptions, and improper MOPS/user-store fault annotation. Because the function may partially modify user memory before faulting, precision in the fixup path matters.

## Test/Build Signals
Signals are successful assembly and runtime tests that inject user write faults at varying offsets, confirming both the partial copy result and the returned uncopied byte count.

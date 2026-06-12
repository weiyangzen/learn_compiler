# Research: sources/linux/arch/arm64/lib/copy_from_user.S

## Purpose
This file implements `__arch_copy_from_user`, the ARM64 low-level copy routine from user memory into kernel memory with fault recovery.

## Important APIs/Data Structures
The exported symbol is `__arch_copy_from_user`. It defines load/store macros for byte, halfword, word, pair, and MOPS copy operations, then delegates the bulk algorithm to `copy_template.S`. The function returns bytes not copied rather than raising faults.

## Control Flow
The function sets up destination end state, stores the original user source in `srcin`, includes the shared bulk-copy template, and returns zero on success. Fault handlers at labels `9996` to `9998` repair destination progress, optionally attempt a final single-byte load/store, and compute the remaining uncopied length.

## Dependencies
It depends on `asm-uaccess` helpers, cache/assembler macros, and the shared algorithm in [`sources/linux/arch/arm64/lib/copy_template.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/copy_template.S). Build integration comes from [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This routine is part of the ARM64 uaccess stack, pairing with `copy_to_user.S`, `clear_user.S`, and exception-table fixups described by [`sources/linux/arch/arm64/mm/extable.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/extable.c).

## Risks
The main risks are template assumptions not matching the uaccess wrappers, miscomputed end pointers during partial faults, and wrong exception annotations on MOPS or pair loads. Because the copy can overrun speculative stages before fault repair, the fixup path must stay exact.

## Test/Build Signals
Signals are assembly success, proper exception table emission, and fault-injection tests where user reads fail at different offsets and the residual count matches bytes left uncopied.

# Research: sources/linux/arch/x86/include/asm/jump_label.h

## Purpose
Implements the x86 static-branch/jump-label assembly contract, including jump-table entry encoding and inline branch helpers built on `asm goto`.

## Important APIs/Data Structures
- Exported or inline routines: `arch_jump_entry_size`
- Important macros/constants: `_ASM_X86_JUMP_LABEL_H`, `HAVE_JUMP_LABEL_BATCH`, `JUMP_TABLE_ENTRY`, `ARCH_STATIC_BRANCH_ASM`, `ARCH_STATIC_BRANCH_ASM`

## Control Flow
Compilation emits a branch or NOP plus a `__jump_table` record; runtime jump-label code later patches those sites, while the inline helpers expose the branch outcome to C.

## Dependencies
- Direct includes: `<asm/asm.h>`, `<asm/nops.h>`, `<linux/stringify.h>`, `<linux/types.h>`.
- Build signal from the file itself: approximately 61 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by the generic static key infrastructure, objtool, and architecture-specific text patching paths to turn branch sites into runtime-patchable jumps or NOPs.

## Risks
Static keys are patched in live text. Wrong entry size or metadata encoding can break branch patching across the kernel.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
